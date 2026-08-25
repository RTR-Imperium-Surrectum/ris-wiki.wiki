# Traits — R

[← all traits](/Tarnholm/ris-wiki/wiki/traits) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

**43** traits whose display name begins with **R**.
[A](/Tarnholm/ris-wiki/wiki/traits-a) · [B](/Tarnholm/ris-wiki/wiki/traits-b) · [C](/Tarnholm/ris-wiki/wiki/traits-c) · [D](/Tarnholm/ris-wiki/wiki/traits-d) · [E](/Tarnholm/ris-wiki/wiki/traits-e) · [F](/Tarnholm/ris-wiki/wiki/traits-f) · [G](/Tarnholm/ris-wiki/wiki/traits-g) · [H](/Tarnholm/ris-wiki/wiki/traits-h) · [I](/Tarnholm/ris-wiki/wiki/traits-i) · [J](/Tarnholm/ris-wiki/wiki/traits-j) · [K](/Tarnholm/ris-wiki/wiki/traits-k) · [L](/Tarnholm/ris-wiki/wiki/traits-l) · [M](/Tarnholm/ris-wiki/wiki/traits-m) · [N](/Tarnholm/ris-wiki/wiki/traits-n) · [O](/Tarnholm/ris-wiki/wiki/traits-o) · [P](/Tarnholm/ris-wiki/wiki/traits-p) · [Q](/Tarnholm/ris-wiki/wiki/traits-q) · **R** · [S](/Tarnholm/ris-wiki/wiki/traits-s) · [T](/Tarnholm/ris-wiki/wiki/traits-t) · [U](/Tarnholm/ris-wiki/wiki/traits-u) · [V](/Tarnholm/ris-wiki/wiki/traits-v) · [W](/Tarnholm/ris-wiki/wiki/traits-w) · [Y](/Tarnholm/ris-wiki/wiki/traits-y) · [Z](/Tarnholm/ris-wiki/wiki/traits-z)

### Race Goer

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Bored by Races](/Tarnholm/ris-wiki/wiki/traits-b#bored-by-races) · cannot fall back below level 1 · never on 6 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Race Goer** | 2 | +15 Popular Standing |
| **Charioteer** | 4 | -3 Electability, +30 Popular Standing |
| **Fanatical Chariot Racer** · epithet _the Charioteer_ | 6 | -1 Management, -6 Electability, +45 Popular Standing |

<details>
<summary>What the game says at each level</summary>

**Race Goer** — This man enjoys racing and all the events of a race day, making him a popular figure with the masses.

**Charioteer** — This man is fanatical in his support for his chariot racing faction, which makes him popular in some quarters and hated in others.

**Fanatical Chariot Racer** — Nothing compares to the thrill of the race for this man. Forget governing or other duties, he spends more time shouting at the circus charioteers than in his own court. At this point, even the horses know his name.


</details>

<details>
<summary>Cultures that never receive it (6)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

Retinue whose arrival is tied to this trait: [Famous Charioteer](/Tarnholm/ris-wiki/wiki/ancillaries-f#famous-charioteer), [Titus Pomponius Atticus](/Tarnholm/ris-wiki/wiki/ancillaries-t#titus-pomponius-atticus).

<details>
<summary>How it is gained — 4 triggers, ending a turn in a settlement, on coming of age, when a building completes in the governed city, on holding races</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `RemainingMPPercentage = 100 and Trait RacesFanRomanVice < 3 and Trait NaturalEnergy > 2 and Trait Reclusive < 2 and Trait Aloof < 1 and CultureType roman and SettlementBuildingExists >= small_stadium` |
| on coming of age | +1 | 20% | `FatherTrait RacesFanRomanVice >= 1` |
| when a building completes in the governed city | +1 | 100% | `CultureType roman and SettlementBuildingFinished >= stadium` |
| on holding races | +1 | 5% | `Trait RacesFanRomanVice < 3 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |

</details>

---

### Radicalised

Appears on family members — generals, governors, leaders · never on 21 of the cultures.

**Effects:** +2 Unrest

> This man has watched political violence claim someone whose cause he shared, and it has hardened something in him. He no longer believes that patience, precedent, or the goodwill of his opponents will secure what he wants. He sees only a choice between winning and being destroyed, and he has decided not to be destroyed.

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Rather Lazy

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Lively](/Tarnholm/ris-wiki/wiki/traits-l#lively), [Determined](/Tarnholm/ris-wiki/wiki/traits-d#determined) · cannot fall back below level 5.

| Level | At points | Effects |
|---|---:|---|
| **Rather Lazy** | 1 | -1 Management |
| **Lazy** | 3 | -2 Management, -1 Command |
| **Indolent** | 5 | -3 Management, -2 Command |
| **Indolent Lardy Joker** · epithet _the Fat_ | 9 | -4 Management, -3 Command |

<details>
<summary>What the game says at each level</summary>

**Rather Lazy** — Inactivity would be this man's favourite pastime, if he could find the energy.

**Lazy** — Why lift a finger when you have slaves standing idle who could do it for you?

**Indolent** — Bodily exertion is for slaves and plebeians, a leader must preserve himself only for the rigours of battle.

**Indolent Lardy Joker** — Not even the danger of battle can inspire this man to rouse himself from his comfortable torpor.


</details>

Retinue whose arrival is tied to this trait: [Man-Hunter](/Tarnholm/ris-wiki/wiki/ancillaries-m#man-hunter).

<details>
<summary>How it is gained — 6 triggers, on coming of age, brother adopted, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 20% | `FatherTrait Slothful >= 1` |
| on coming of age | +1 | 5% | `Trait NaturalEnergy < 3` |
| brother adopted | +1 | 1% | always |
| at the end of the character's turn | +1 | 1% | `Trait Slothful >= 1 and Trait NaturalEnergy < 4` |
| at the end of the character's turn | +1 | 1% | `Trait NaturalEnergy < 4 and RandomPercent < 5 and RemainingMPPercentage = 100` |
| at the end of the character's turn | +1 | 1% | `Trait TurnsAlive > 5 and RandomPercent < 20` |

</details>

---

### Rational Beliefs

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Rational Concerns](/Tarnholm/ris-wiki/wiki/traits-r#rational-concerns) · cannot fall back below level 3.

| Level | At points | Effects |
|---|---:|---|
| **Rational Beliefs** | 1 | +1 Management |
| **Pragmatic** | 3 | +2 Management, +1 Command, -1 Troop Morale |
| **Utterly Pragmatic** | 5 | -1 Influence, +3 Management, +1 Command, -2 Troop Morale |

<details>
<summary>What the game says at each level</summary>

**Rational Beliefs** — For this man, the stars are just pretty lights in the night sky. They don’t whisper secrets or guide his destiny. Frankly, he finds the idea that twinkling dots control his future to be rather laughable.

**Pragmatic** — This man has a mind as practical as a hammer. He tolerates no superstitious nonsense from his followers and believes more in good boots than in good omens.

**Utterly Pragmatic** — To this man, the world is a simple, logical place, no magic, no gods poking their noses in. Some whisper that he’s tempting the gods with his beliefs, but he’s confident that lightning strikes are purely coincidental.


</details>

Retinue whose arrival is tied to this trait: [Andronicus of Cyrrhus](/Tarnholm/ris-wiki/wiki/ancillaries-a#andronicus-of-cyrrhus), [Aristarchus](/Tarnholm/ris-wiki/wiki/ancillaries-a#aristarchus), [Attalus of Rhodes](/Tarnholm/ris-wiki/wiki/ancillaries-a#attalus-of-rhodes), [Gallos of Kybele](/Tarnholm/ris-wiki/wiki/ancillaries-g#gallos-of-kybele), [Gallos of Kybele](/Tarnholm/ris-wiki/wiki/ancillaries-g#gallos-of-kybele-gallos-kybele2), [Gallos of Kybele](/Tarnholm/ris-wiki/wiki/ancillaries-g#gallos-of-kybele-gallos-kybele3), [Geminus of Rhodes](/Tarnholm/ris-wiki/wiki/ancillaries-g#geminus-of-rhodes), [Geography Scholar](/Tarnholm/ris-wiki/wiki/ancillaries-g#geography-scholar), [Hierodule of Ma](/Tarnholm/ris-wiki/wiki/ancillaries-h#hierodule-of-ma), [Hierodule of Ma](/Tarnholm/ris-wiki/wiki/ancillaries-h#hierodule-of-ma-hierodule-of-ma2), [Hierodule of Ma](/Tarnholm/ris-wiki/wiki/ancillaries-h#hierodule-of-ma-hierodule-of-ma3), [High Priest of Astarte](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), and 217 more.

<details>
<summary>How it is gained — 7 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 2% | always |
| when offered for adoption | +1 | 2% | always |
| lesser general offered for adoption | +1 | 2% | always |
| on coming of age | +1 | 20% | `FatherTrait Pragmatic >= 1` |
| ending a turn in a settlement | +1 | 2% | `RemainingMPPercentage = 100 and SettlementBuildingExists = governors_house and RandomPercent < 10 and Trait NaturalIntelligence < 4 and ( Trait Wealthy < 3 or Trait Wealthy_Barbarian < 3 )` |
| at the end of the character's turn | +1 | 2% | `not EndedInSettlement and RemainingMPPercentage > 80 and InBarbarianLands and RandomPercent < 10 and Trait NaturalIntelligence > 3` |
| at the end of the character's turn | +1 | 1% | `Trait Unschooled >= 1 and Trait Unschooled < 3` |

</details>

---

### Rational Concerns

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Rational Beliefs](/Tarnholm/ris-wiki/wiki/traits-r#rational-beliefs) · cannot fall back below level 3.

| Level | At points | Effects |
|---|---:|---|
| **Rational Concerns** | 1 | +1 Troop Morale |
| **Superstitious** | 3 | -1 Management, +1 Troop Morale, -1 Influence |
| **Hugely Superstitious** | 5 | -2 Management, -2 Troop Morale, -2 Influence |

<details>
<summary>What the game says at each level</summary>

**Rational Concerns** — This rational man takes sensible precautions against the unseen and unknown, the things that natural philosophers dismiss.

**Superstitious** — Unless the heavens are right and the signs propitious, this man will do little of significance.

**Hugely Superstitious** — This man cannot rise from his bed without checking his horoscope, consulting a soothsayer, taking an augury, and seeing that the wild birds are flying in a propitious direction…


</details>

Retinue whose arrival is tied to this trait: [Antiochos of Athens](/Tarnholm/ris-wiki/wiki/ancillaries-a#antiochos-of-athens), [Appolonius](/Tarnholm/ris-wiki/wiki/ancillaries-a#appolonius-appolonius-of-perge), [Astrologer](/Tarnholm/ris-wiki/wiki/ancillaries-a#astrologer), [Astronomy Scholar](/Tarnholm/ris-wiki/wiki/ancillaries-a#astronomy-scholar), [Augur](/Tarnholm/ris-wiki/wiki/ancillaries-a#augur), [Cackling Crone](/Tarnholm/ris-wiki/wiki/ancillaries-c#cackling-crone), [Harkhebi](/Tarnholm/ris-wiki/wiki/ancillaries-h#harkhebi), [Haruspex](/Tarnholm/ris-wiki/wiki/ancillaries-h#haruspex), [Magician](/Tarnholm/ris-wiki/wiki/ancillaries-m#magician), [Mystic](/Tarnholm/ris-wiki/wiki/ancillaries-m#mystic), [Oracle](/Tarnholm/ris-wiki/wiki/ancillaries-o#oracle), [Pythia](/Tarnholm/ris-wiki/wiki/ancillaries-p#pythia), and 4 more.

<details>
<summary>How it is gained — 7 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 2% | always |
| when offered for adoption | +1 | 2% | always |
| lesser general offered for adoption | +1 | 2% | always |
| on coming of age | +1 | 20% | `FatherTrait Superstitious >= 1` |
| on coming of age | +1 | 2% | always |
| character damaged by disaster | +1 | 80% | `RandomPercent < 5` |
| at the end of the character's turn | +1 | 1% | `Trait Superstitious >= 1` |

</details>

---

### Rebellious

Appears on family members — generals, governors, leaders · **9** levels · pulls against [Apparently Loyal](/Tarnholm/ris-wiki/wiki/traits-a#apparently-loyal) · cannot fall back below level 1.

| Level | At points | Effects |
|---|---:|---|
| **Rebellious** | 1 | -5 Bribe Resistance, -2 Law |
| **Seditious** | 2 | -3 Bribe Resistance, -1 Law |
| **Venal** | 3 | -2 Bribe Resistance |
| **Unreliable** | 4 | -1 Bribe Resistance |
| **Undecided** | 5 | no stat effects |
| **Reliable** | 6 | +5 Bribe Resistance |
| **Ever-Faithful** | 7 | +10 Bribe Resistance |
| **Devoted** | 8 | +15 Bribe Resistance, +1 Law |
| **Zealous** | 9 | +2 Law, +20 Bribe Resistance |

<details>
<summary>What the game says at each level</summary>

**Rebellious** — This man was born with a particular talent: rebelling against with everyone. Loyalty? Means nothing to him! He lives by the motto, “Rules are meant to be broken,” especially when someone else is making them.

**Seditious** — Never trust a man who talks to himself more than to others. This fellow is convinced that everyone’s out to get him, so he preempts them by scheming against everyone first. Always one step away from causing unrest, make sure to keep an eye on him, preferably from a distance.

**Venal** — For this man, loyalty is directly proportional to the weight of your purse. He’s less a general and more like a mercenary, selling his services to the highest bidder. Expect him to be on your side, until someone else makes a better offer.

**Unreliable** — This man has the remarkable ability to change his mind more often than he changes his tunic. One moment he’s your loyal supporter, the next, he’s wondering whether the grass is greener on the other side of the battlefield.

**Undecided** — This general can’t quite decide whether to be loyal or just highly skeptical of everyone around him. His uncertainty could be a liability, but at least he won’t rush into anything foolish. Probably.

**Reliable** — A trustworthy ally, this man willingly sacrifices for the greater good and remains steadfast in his devotion to his people. While he expects recognition for his services, he can be relied upon to remain loyal in times of need.

**Ever-Faithful** — If you’re looking for a man who will follow you to the ends of the earth and then some, this is your guy. Blind to your flaws and deaf to criticism, he’ll stick by you even when it’s clearly a terrible idea.

**Devoted** — This man’s dedication to his cause is as solid as the walls of Troy, good luck trying to break it down. He’s the kind of loyal that no bribe can’t change, which is both a blessing and a curse. On the one hand, he’s completely reliable; on the other, he’s utterly inflexible.

**Zealous** — For this man, loyalty is everything. He would march into Hades itself if you asked him to. While he might lack the subtleness for politics, he’s the kind of man you want by your side. Just don’t expect him to take “no” for an answer.


</details>

Retinue whose arrival is tied to this trait: [Dioiketes](/Tarnholm/ris-wiki/wiki/ancillaries-d#dioiketes), [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates), [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates-epistates2), [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates-epistates3), [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates-epistates4), [Loyal Retainer](/Tarnholm/ris-wiki/wiki/ancillaries-l#loyal-retainer), [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch), [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch-nomarch2), [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch-nomarch3), [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch-nomarch4), [Palatine Guard](/Tarnholm/ris-wiki/wiki/ancillaries-p#palatine-guard), [Priest of Eacus](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), and 15 more.

<details>
<summary>How it is gained — 57 triggers, on coming of age, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +2 | 100% | always |
| on coming of age | +1 | 15% | always |
| on coming of age | +1 | 10% | always |
| on coming of age | +1 | 70% | always |
| on coming of age | +1 | 60% | always |
| on coming of age | +1 | 55% | always |
| on coming of age | +1 | 50% | always |
| on coming of age | +1 | 50% | always |
| on coming of age | +2 | 100% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 2` |
| on coming of age | +1 | 25% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 2` |
| on coming of age | +1 | 100% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 3` |
| on coming of age | +1 | 25% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 3` |
| when offered for marriage | +2 | 100% | always |
| when offered for marriage | +1 | 70% | always |
| when offered for marriage | +1 | 60% | always |
| when offered for marriage | +1 | 55% | always |
| when offered for marriage | +1 | 50% | always |
| when offered for marriage | +1 | 50% | always |
| when offered for marriage | +2 | 100% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 2` |
| when offered for marriage | +1 | 25% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 2` |
| when offered for marriage | +1 | 100% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 3` |
| when offered for marriage | +1 | 25% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 3` |
| when offered for adoption | +2 | 100% | always |
| when offered for adoption | +1 | 70% | always |
| when offered for adoption | +1 | 60% | always |
| when offered for adoption | +1 | 55% | always |
| when offered for adoption | +1 | 50% | always |
| when offered for adoption | +1 | 50% | always |
| when offered for adoption | +2 | 100% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 2` |
| when offered for adoption | +1 | 25% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 2` |
| when offered for adoption | +1 | 100% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 3` |
| when offered for adoption | +1 | 25% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 3` |
| lesser general offered for adoption | +2 | 100% | always |
| lesser general offered for adoption | +1 | 70% | always |
| lesser general offered for adoption | +1 | 60% | always |
| lesser general offered for adoption | +1 | 55% | always |
| lesser general offered for adoption | +1 | 50% | always |
| lesser general offered for adoption | +1 | 50% | always |
| lesser general offered for adoption | +2 | 100% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 2` |
| lesser general offered for adoption | +1 | 25% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 2` |
| lesser general offered for adoption | +1 | 100% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 3` |
| lesser general offered for adoption | +1 | 25% | `Trait Selflessness > 3 and Trait LoyaltyLevel = 3` |
| at the start of the character's turn | +2 | 100% | `Trait LoyaltyLevel < 1 and AgentType = family and Trait STRating < 1` |
| at the start of the character's turn | +1 | 70% | `Trait LoyaltyLevel < 1 and AgentType = family and Trait STRating < 1` |
| at the start of the character's turn | +1 | 60% | `Trait LoyaltyLevel < 1 and AgentType = family and Trait STRating < 1` |
| at the start of the character's turn | +1 | 55% | `Trait LoyaltyLevel < 1 and AgentType = family and Trait STRating < 1` |
| at the start of the character's turn | +1 | 50% | `Trait LoyaltyLevel < 1 and AgentType = family and Trait STRating < 1` |
| at the start of the character's turn | +1 | 25% | `Trait LoyaltyLevel < 1 and AgentType = family and Trait STRating < 1` |
| at the start of the character's turn | +2 | 100% | `Trait LoyaltyLevel < 7 and IsFactionLeader` |
| at the end of the character's turn | +1 | 10% | `Trait Denied_Triumph = 1 and Trait LoyaltyLevel > 1` |
| at the end of the character's turn | +1 | 25% | `IsGeneral and FactionLeaderTrait Artemis_Patron > 0` |
| at the end of the character's turn | +1 | 15% | `IsGeneral and FactionLeaderTrait Neglects_Artemis > 0` |
| at the end of the character's turn | +1 | 50% | `Trait Punishment_Accepted > 0 and Trait LoyaltyLevel > 1 and Trait LoyaltyLevel < 7 and ( Trait Prim > 0 or Trait Upright > 0 or Trait Duty > 0 or Trait Coward > 0 or Trait Just > 0 or Trait LenientJustice > 0 or Trait B…` |
| at the end of the character's turn | +1 | 50% | `Trait Punishment_Accepted > 0 and Trait LoyaltyLevel < 9 and ( Trait Corrupt > 0 or Trait Greed > 0 or Trait Pompous > 0 or Trait Insane > 0 or Trait Unjust > 0 or Trait HarshJustice > 0 or Trait Envy > 0 or Trait Brave …` |
| at the end of the character's turn | +1 | 50% | `Trait Punishment_Refused > 0 and Trait LoyaltyLevel > 1 and Trait LoyaltyLevel < 7 and ( Trait Prim > 0 or Trait Upright > 0 or Trait Duty > 0 or Trait Coward > 0 or Trait BadGeneral > 0 or Trait BadCommander > 0 or Trai…` |
| at the end of the character's turn | +1 | 50% | `Trait Punishment_Refused > 0 and Trait LoyaltyLevel < 9 and ( Trait Corrupt > 0 or Trait Greed > 0 or Trait Pompous > 0 or Trait Insane > 0 or Trait Envy > 0 or Trait Brave > 0 or Trait GoodGeneral > 0 or Trait GoodComma…` |
| at the end of the character's turn | +1 | 1% | `Trait LoyaltyLevel < 7 and Trait Upright > 1 and Trait Selflessness > 3` |

</details>

---

### Reckless

Appears on family members — generals, governors, leaders · at most **2** characters may hold it.

**Effects:** -1 Troop Morale, -1 Influence

> This man's recent refusal to stop his soldiers from stoning a noble legionary to death on suspicious, and now proven false, allegations, has only been the latest in a long string of reckless behaviours that have cost him standing in the eyes of his men, as well as the Senate and People of Rome.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 2% | `Trait Reckless < 1 and not EndedInSettlement and RemainingMPPercentage > 50 and Trait Selflessness < 4 and Trait Temperament < 4 and Trait PlainRomanVirtue < 1 and Trait NaturalIntelligence < 4 and Trait VictorRomanVirtu…` |
| at the end of the character's turn | +1 | 5% | `Trait Reckless < 1 and not EndedInSettlement and RemainingMPPercentage > 50 and Trait Temperament < 4 and Trait PlainRomanVirtue < 1 and Trait NaturalIntelligence < 4 and Trait VictorRomanVirtue < 1 and Trait Deranged > …` |

</details>

---

### Reckless Strategist

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Understanding of Strategy](/Tarnholm/ris-wiki/wiki/traits-u#understanding-of-strategy) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Reckless Strategist** | 3 | -1 Command |
| **Inept Strategist** | 6 | -2 Command, -1 Troop Morale |
| **Stubborn Strategist** | 12 | -3 Command, -2 Troop Morale |

<details>
<summary>What the game says at each level</summary>

**Reckless Strategist** — This man is notorious for his reckless tactics, frequently gambling with the lives of his soldiers in pursuit of glory and victory. His impulsive decision-making and disregard for caution often results in costly casualties and strategic blunders, leaving his army vulnerable to counterattacks and ambushes.

**Inept Strategist** — This man’s strategic acumen is similar to a one-legged horse in a race. It’s there, but don’t expect it to get very far. Despite his best intentions, his incompetence has earned him a reputation as a liability on the battlefield, with his troops often wondering if he’s secretly working for the enemy, given the frequency of his failures.

**Stubborn Strategist** — Like a dog with a bone, this man refuses to let go, even when the situation calls for a different approach on his strategy. His reluctance to listen to advice or consider alternative approaches often leads to avoidable defeats and missed opportunities for victory. Despite his failures, he remains unwilling to acknowledge his shortcomings or learn from past mistakes.


</details>

<details>
<summary>How it is gained — 46 triggers, on coming of age, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +3 | 2% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for marriage | +3 | 2% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for adoption | +3 | 2% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +3 | 2% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| at the start of the character's turn | +3 | 2% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3 and Trait ICERating < 1 and AgentType = family` |
| at the start of the character's turn | +3 | 2% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3 and Trait ICERating < 1 and AgentType = family` |
| after a battle | +1 | 40% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and I_ConflictType Normal and BattleOdds >= 0.5 and not Toggled gradual trait loss` |
| after a battle | +1 | 40% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait GoodAttacker = 0` |
| after a battle | +1 | 30% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait GoodAttacker > 0` |
| after a battle | +1 | 25% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and I_ConflictType Normal and BattleOdds >= 0.5 and not Toggled gradual trait loss` |
| after a battle | +1 | 25% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss` |
| after a battle | +1 | 25% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait BadDefender < 3` |
| after a battle | +1 | 25% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and not Toggled gradual trait loss` |
| after a battle | +1 | 25% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait GoodAttacker = 0` |
| after a battle | +1 | 20% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait GoodAttacker > 0` |
| after a battle | +1 | 15% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and not Toggled gradual trait loss and CharacterIsLocal` |
| after a battle | +1 | 15% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait GoodDefender = 0 and CharacterIsLocal` |
| after a battle | +1 | 10% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait GoodDefender > 0` |
| after a battle | +1 | 20% | `IsGeneral and not WonBattle and BattleOdds > 1.5 and not Toggled gradual trait loss and PercentageOfArmyKilled > 15` |
| after a battle | +1 | 15% | `IsGeneral and not WonBattle and BattleOdds > 1.5 and not Toggled gradual trait loss and PercentageOfArmyKilled > 15` |
| after a battle | +1 | 15% | `IsGeneral and not WonBattle and BattleOdds > 1.5 and Toggled gradual trait loss and Trait GoodCommander = 0 and PercentageOfArmyKilled > 15` |
| after a battle | +1 | 10% | `IsGeneral and not WonBattle and BattleOdds > 1.5 and Toggled gradual trait loss and Trait GoodCommander = 0 and PercentageOfArmyKilled > 15` |
| after a battle | +1 | 15% | `IsGeneral and not WonBattle and BattleOdds > 1.5 and Toggled gradual trait loss and Trait GoodCommander > 0 and CharacterIsLocal` |
| after a battle | +1 | 10% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and not Toggled gradual trait loss` |
| after a battle | +1 | 10% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and Toggled gradual trait loss and Trait GoodRiskyAttacker = 0` |
| after a battle | +1 | 20% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and not Toggled gradual trait loss` |
| after a battle | +1 | 15% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and Toggled gradual trait loss and Trait GoodRiskyDefender = 0` |
| after a battle | +1 | 15% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and Toggled gradual trait loss and Trait GoodRiskyDefender > 0` |
| after a battle | +1 | 10% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds <= 0.16 and not Toggled gradual trait loss` |
| after a battle | +1 | 10% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds <= 0.16 and Toggled gradual trait loss and Trait GoodRiskyAttacker = 0` |
| after a battle | +1 | 15% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds <= 0.16 and Toggled gradual trait loss and Trait GoodRiskyAttacker > 0` |
| after a battle | +1 | 15% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds <= 0.16 and not Toggled gradual trait loss` |
| after a battle | +1 | 15% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds <= 0.16 and Toggled gradual trait loss and Trait GoodRiskyDefender = 0` |
| after a battle | +1 | 10% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds <= 0.16 and Toggled gradual trait loss and Trait GoodRiskyDefender > 0` |
| pre battle withdrawal | +1 | 1% | `IsGeneral and I_WithdrawsBeforeBattle and BattleOdds > 2` |
| after a battle | +1 | 5% | `IsGeneral and PercentageOfArmyKilled > 40 and not WonBattle` |
| after a battle | +1 | 20% | `IsGeneral and PercentageOfArmyKilled > 30 and not WonBattle and CharacterIsLocal` |
| on coming of age | +3 | 2% | `FatherTrait PoliticsSkill >= 2` |
| on coming of age | +3 | 10% | `FatherTrait BadTactician >= 1` |
| on coming of age | +3 | 10% | `CultureType carthaginian and Trait Ignorance < 1 and Trait Scholarly < 1 and Trait Unschooled < 1 and Trait NaturalIntelligence > 3` |
| on coming of age | +3 | 10% | `CultureType greek and Trait Ignorance < 1 and Trait Scholarly < 1 and Trait Unschooled < 1 and Trait NaturalIntelligence > 3` |
| when offered for adoption | +3 | 5% | `CultureType greek and Trait Ignorance < 1 and Trait Scholarly < 1 and Trait Unschooled < 1 and Trait NaturalIntelligence > 3` |
| at the end of the character's turn | +1 | 1% | `IsGeneral and ( Trait Uninterested_Languages < 2 or Trait Uninterested_Humanities < 2 or Trait Uninterested_Sciences < 2 or Trait Uninterested_Military < 2 ) and Trait Ignorance > 0 and RandomPercent < 10 and Trait Natur…` |
| ending a turn in a settlement | +1 | 1% | `IsGeneral and Trait Uninterested_Military = 1 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Trait Interested_Sciences > 1 and Attribute Command < 3 and Trait NaturalMilitarySkill < 1 and Trait GeneralExperience < 4 and Trait Scholarly > 1 and RandomPercent < 10` |
| at the end of the character's turn | +1 | 1% | `Trait Uninterested_Military > 1 and Attribute Command < 5` |

</details>

---

### Recruiting Officer

Appears on family members — generals, governors, leaders · pulls against [Temple Tax Officer](/Tarnholm/ris-wiki/wiki/traits-t#temple-tax-officer), [General of the Army](/Tarnholm/ris-wiki/wiki/traits-g#general-of-the-army) · at most **2** characters may hold it.

**Effects:** +6 Training Units, +1 Influence, +6 Movement Points

> This man has been elected as recruiting officer and he's now in charge of contacting and recruiting mercenaries in times of war. He spends his days persuading mercenaries to fight for Carthage, and has become quite the popular fellow among warriors-for-hire. After all, when the war drums sound, who doesn’t love a generous recruiter with a bag of gold?

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 30% | `Trait SCartWarLeader < 1 and Trait PoliticalSupport > 1 and Attribute Influence >= 2 and Trait Carthage_Disgrace < 1 and Trait CarthWarLeader < 1 and Trait Recruiting_Officer < 0 and Trait SCartWarLeader < 1` |
| at the end of the character's turn | +1 | 30% | `FactionType carthage and Trait NaturalIntelligence > 2 and Trait NaturalEnergy > 2 and Trait GeneralExperience > 2 and Trait Recruiting_Officer < 0 and Trait CarthWarLeader < 1 and Trait SCartWarLeader < 1` |

</details>

---

### Refuses Local Culture

Appears on family members — generals, governors, leaders · pulls against [Resists Local Culture](/Tarnholm/ris-wiki/wiki/traits-r#resists-local-culture), [Resists Local Culture](/Tarnholm/ris-wiki/wiki/traits-r#resists-local-culture-low-roman-hybridization), [Embraced Local Culture](/Tarnholm/ris-wiki/wiki/traits-e#embraced-local-culture), [Embraced Local Culture](/Tarnholm/ris-wiki/wiki/traits-e#embraced-local-culture-high-roman-hybridization), [Adopted Local Culture](/Tarnholm/ris-wiki/wiki/traits-a#adopted-local-culture) · never on 13 of the cultures.

**Effects:** +1 Unrest, +1 Command

> Though in foreign lands, this general still holds strong to his homeland’s customs, refusing to give up his warm woolen cloak or his shiny golden brooch. He still uses his native weapons and speaks only his own tongue. He's not preoccupied with forming bonds with the locals, and only has a few alliances outside his retinue, making him an outlier among the elite.

<details>
<summary>Cultures that never receive it (13)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 8 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +2 | 40% | `Trait High_Cultural_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Cultural_Hybridization < 1 and Trait Selflessness < 5 and HasResource aor_bosporan` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Cultural_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Cultural_Hybridization < 1 and HasResource aor_bosporan` |
| ending a turn in a settlement | +2 | 40% | `Trait High_Cultural_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Cultural_Hybridization < 1 and Trait Selflessness < 5 and HasResource aor_pergamene` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Cultural_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Cultural_Hybridization < 1 and HasResource aor_pergamene` |
| ending a turn in a settlement | +2 | 40% | `Trait High_Cultural_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Cultural_Hybridization < 1 and Trait Selflessness < 5 and HasResource asia_minor` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Cultural_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Cultural_Hybridization < 1 and HasResource asia_minor` |
| ending a turn in a settlement | +2 | 40% | `Trait High_Cultural_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Cultural_Hybridization < 1 and Trait Selflessness < 5 and HasResource pontic_land` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Cultural_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Cultural_Hybridization < 1 and HasResource pontic_land` |

</details>

---

### Rejected by the Army

Appears on family members — generals, governors, leaders · pulls against [Accepted by the Army](/Tarnholm/ris-wiki/wiki/traits-a#accepted-by-the-army) · at most **2** characters may hold it.

**Effects:** -1 Command, -1 Troop Morale, -1 Line of Sight, -80 Siege Engineering

> Formed by Carthaginian soldiers together with some Semitized soldiers with citizenship from this army, the Military Assembly has rejected this man as commander, making it clear they’d rather follow a stray dog than take orders from him.

<details>
<summary>How it is gained — 3 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 25% | `FactionType carthage and CharacterIsLocal and Trait People_Camp_Accepts < 1 and Trait People_Camp_Rejects < 1 and Trait Carthaginian_Citizens = 1 and ( Trait BadCommander > 0 or Trait Unknown > 1 or Trait Indebted > 1 or…` |
| at the end of the character's turn | +1 | 40% | `FactionType carthage and CharacterIsLocal and Trait People_Camp_Accepts < 1 and Trait People_Camp_Rejects < 1 and Trait Carthaginian_Aristocrat = 1 and Attribute Influence < 8 and ( Trait BadCommander > 0 or Trait Unknow…` |
| at the end of the character's turn | +1 | 2% | `FactionType carthage and Trait People_Camp_Accepts = 1 and ( Trait Carthage_Disgrace > 0 or Trait BadCommander > 0 or Trait BadGeneral > 1 or Trait Unknown > 1 or Trait Indebted > 1 or Trait BadAttacker > 1 or Trait Anxi…` |

</details>

---

### Renamed Land

Appears on family members — generals, governors, leaders · at most **5** characters may hold it · never on 13 of the cultures.

**Effects:** +1 Unrest, +2 Influence

> Upon arriving, this general declared that this was his new homeland. He seized a large plot of land, built an impressive wooden hall, and named the entire area after his tribe. The locals, already confused by his wild hair and louder-than-necessary drinking songs, now refer to the land by its new “barbaric” name, though usually with a roll of the eyes. He doesn’t mind, he likes the sound of it. It’s a mark of his growing influence, and soon, everyone will be following his people traditions, whether they like it or not.

<details>
<summary>Cultures that never receive it (13)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 10% | `Trait NaturalCharisma > 2 and ( Trait High_Cultural_Hybridization > 0 or Trait High_Hellenic_Hybridization > 0 or Trait High_Roman_Hybridization > 0 ) and CultureType celtiberian and Trait Renamed_Land < 1 and Trait Semi…` |

</details>

---

### Renowned

Appears on family members — generals, governors, leaders · **5** levels · pulls against [Ignored by the People](/Tarnholm/ris-wiki/wiki/traits-i#ignored-by-the-people) · cannot fall back below level 5 · never on 1 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Renowned** | 5 | +1 Local Popularity |
| **Popular General** | 10 | +2 Local Popularity, +1 Personal Security, -1 Loyalty |
| **Famous General** | 20 | +1 Influence, +2 Local Popularity, +2 Personal Security, -1 Loyalty |
| **Hero of his Time** · epithet _the Acclaimed_ | 40 | +2 Influence, +2 Local Popularity, +3 Personal Security, -2 Loyalty |
| **Loved by All** · epithet _the Great_ | 60 | +2 Influence, +3 Local Popularity, +4 Personal Security, -2 Loyalty |

<details>
<summary>What the game says at each level</summary>

**Renowned** — Due to his achievements and noble behaviour, this man has gained quite a reputation within the common people for his refined skills as a leader. His name has reached the streets of the capital as the people think of him as a capable man.

**Popular General** — Due to his achievements and noble behaviour, this man has gained a good reputation within the common people for his great skills as a leader. His name is now openly mentioned in the capital by the common people as someone to admire and respect!

**Famous General** — Due to his achievements and impressive conquests, this man is known to both friend and foe as a highly skilled leader and is given the appropriate respect by them. When he walks through the capital, the streets burst with applauses and shouts of admiration. His deeds have made him the people’s champion!

**Hero of his Time** — Due to his many achievements, impressive conquests and noble behaviour, this man is greatly admired by both friends and foes as a great leader, worthy of their utmost respect. His name is proudly announced across all the cities as a beloved leader by the common people and some fear that may he try to become a despot, the people might actually support him...

**Loved by All** — This man is widely considered by his people as one of finest Generals in history! While this is a tremendous achievement, it also brings fear to many that he may use the immense support given by the populace to become a despot with unlimited power over others. For now, he is just content with hearing the people sing his name and praise his many feats!


</details>

<details>
<summary>Cultures that never receive it (1)</summary>

[Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

Retinue whose arrival is tied to this trait: [Barbarian Hostage](/Tarnholm/ris-wiki/wiki/ancillaries-b#barbarian-hostage), [Epigonus of Pergamum](/Tarnholm/ris-wiki/wiki/ancillaries-e#epigonus-of-pergamum), [Rune Engraver](/Tarnholm/ris-wiki/wiki/ancillaries-r#rune-engraver).

<details>
<summary>How it is gained — 19 triggers, after a battle, on capturing a settlement, general capture wonder, leader destroyed faction</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| after a battle | +1 | 80% | `IsGeneral and WonBattle and not CultureType roman` |
| on capturing a settlement | +1 | 80% | `not CultureType roman and not CultureType barbarian and not CultureType dacian and not CultureType brittonic and not CultureType germanic and not CultureType celtiberian` |
| on capturing a settlement | +1 | 10% | `not CultureType roman and not CultureType barbarian and not CultureType dacian and not CultureType brittonic and not CultureType germanic and not CultureType celtiberian` |
| on capturing a settlement | +1 | 80% | `IsGeneral and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic or CultureType celtiberian )` |
| on capturing a settlement | +1 | 10% | `IsGeneral and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic or CultureType celtiberian )` |
| general capture wonder | +5 | 100% | `not CultureType roman` |
| leader destroyed faction | +4 | 100% | `not CultureType roman` |
| when a building completes in the governed city | +1 | 1% | `GovernorTaxLevel < tax_high and Trait BadAdministrator < 1` |
| at the end of the character's turn | +1 | 15% | `Trait NaturalCharisma > 3 and Trait PublicAtheism < 1 and Trait BadAdministrator < 1` |
| at the end of the character's turn | +1 | 10% | `Trait Just > 1 and Trait PublicAtheism < 1 and Trait BadAdministrator < 1` |
| at the end of the character's turn | +1 | 5% | `Trait LenientJustice > 1 and Trait PublicAtheism < 1 and Trait BadAdministrator < 1` |
| at the end of the character's turn | +1 | 5% | `Trait NaturalCharisma > 2 and Trait PublicAtheism < 1 and Trait KindRuler > 1` |
| at the end of the character's turn | +1 | 5% | `Trait GeneralExperience > 3 and Trait PublicAtheism < 1 and Trait HarshJustice < 1 and Trait HarshRuler < 1 and Trait Unjust < 1 and Trait BadAdministrator < 1` |
| at the end of the character's turn | +1 | 5% | `IsGeneral and Trait PublicAtheism < 1 and Trait VictorOthersVirtue > 1 and Trait HarshJustice < 1 and Trait HarshRuler < 1 and Trait Unjust < 1 and Trait BadAdministrator < 1 and Trait ICERating > 5` |
| at the end of the character's turn | +1 | 3% | `IsGeneral and Trait PublicAtheism < 1 and Trait VictorOthersVirtue > 1 and Trait HarshJustice < 1 and Trait HarshRuler < 1 and Trait Unjust < 1 and Trait BadAdministrator < 1 and Trait NaturalCharisma > 4` |
| at the end of the character's turn | +1 | 5% | `IsGeneral and Trait PublicAtheism < 1 and Trait VictorRomanVirtue > 1 and Trait HarshJustice < 1 and Trait HarshRuler < 1 and Trait Unjust < 1 and Trait BadAdministrator < 1 and Trait ICERating > 5` |
| at the end of the character's turn | +1 | 35% | `IsGeneral and Trait SpoilsPopular > 0` |
| at the end of the character's turn | +1 | 30% | `IsGeneral and Trait SpoilsPopular > 0` |
| character selected | +3 | 100% | `IsGeneral and Trait Triumphal_Right = 1 and DistanceCapital < 3` |

</details>

---

### Represented in Local Art

Appears on family members — generals, governors, leaders · at most **5** characters may hold it · never on 13 of the cultures.

**Effects:** -2 Unrest, +1 Influence

> This general’s arrival to this land was so remarkable that the locals have immortalized him in their art. He and his warriors are now represented in pottery scenes, beautifully detailed friezes, and sculptures that don’t quite do his biceps justice. Whether depicted heroically battling foes or lounging in god-like poses, he has become the local sensation.

<details>
<summary>Cultures that never receive it (13)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 10% | `Trait NaturalCharisma > 2 and ( Trait High_Roman_Hybridization > 0 or Trait High_Hellenic_Hybridization > 0 ) and Trait Represented_Local_Art < 1 and Trait Semi_Native_Conqueror < 1 and Trait Granchild_Conqueror < 1 and …` |

</details>

---

### Reserved

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Extroverted](/Tarnholm/ris-wiki/wiki/traits-e#extroverted), [Welcoming To Foreigners](/Tarnholm/ris-wiki/wiki/traits-w#welcoming-to-foreigners), [Cheerful](/Tarnholm/ris-wiki/wiki/traits-c#cheerful), [Lively](/Tarnholm/ris-wiki/wiki/traits-l#lively) · at most **40** characters may hold it · cannot fall back below level 5.

| Level | At points | Effects |
|---|---:|---|
| **Reserved** | 1 | -1 Influence |
| **Antisocial** | 2 | -2 Influence |
| **Recluse** | 3 | -3 Influence, -1 Troop Morale |
| **Hermit** | 4 | -4 Influence, -2 Troop Morale |

<details>
<summary>What the game says at each level</summary>

**Reserved** — Never the life of the party, this man prefers to keep his opinions to himself and to ponder things rather than discussing them, but he is willing to be forthright when the proper occasion arises.

**Antisocial** — Tactless is often a word that comes up when talking about this man, he tends to keep conversation to a minimum and speaks only as much as necessary. His short answers and unapproachable manner tend to alienate those whose respect and allegiance he needs.

**Recluse** — Something about humanity just seems to rub this man the wrong way and he prefers to avoid associating with his fellows whenever possible. He often prefers the solitude of his house to the confusion of the city, rarely venturing into public. He spends most of his time in quiet contemplation or tending to his private garden. His reclusive nature makes him mysterious, but it also means he’s out of touch with the needs of his troops and subordinates.

**Hermit** — This man has withdrawn completely from society and is seen somewhat less frequently than the bearer of the Ring of Gyges. While this makes it nearly impossible for him to be an effective commander or governor, it does make him something of a mythical figure to those who know of his existence. On the rare occasions when he does deign to appear in public and utter something, his words carry something near the weight of a prophetic declaration and are looked upon as words of true, if often incomprehensible, wisdom.


</details>

<details>
<summary>How it is gained — 10 triggers, when offered for adoption, ending a turn in a settlement, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for adoption | +1 | 5% | `Trait STRating < 1 and Trait Temperament = 1 and Trait Selflessness = 2` |
| when offered for adoption | +1 | 5% | `Trait STRating < 1 and Trait Temperament = 2 and Trait Selflessness = 1` |
| ending a turn in a settlement | +1 | 1% | `Trait LoyaltyLevel < 6 and DistanceCapital > 160 and not IsFactionLeader and not IsFactionHeir and Trait Bored > 1 and CharacterIsLocal and Trait Humble < 1 and RandomPercent < 10` |
| at the end of the character's turn | +1 | 1% | `Trait NaturalCharisma < 4 and Trait Reclusive > 0 and not InEnemyLands and RemainingMPPercentage = 100` |
| at the end of the character's turn | +1 | 1% | `Trait Survivor >= 1 and Trait Survivor < 3 and Trait Temperament < 4 and Trait Selflessness > 2 and RandomPercent < 40` |
| at the end of the character's turn | +2 | 100% | `Trait CelticFeast = 1 and Trait TurnsAlive > 4 and not IsFactionLeader and I_TurnNumber >=  6` |
| at the end of the character's turn | +1 | 25% | `Trait CelticFeast = 1 and Trait TurnsAlive > 4 and not IsFactionLeader and I_TurnNumber >=  6` |
| at the end of the character's turn | +1 | 20% | `Trait CelticFeast = 1 and Trait TurnsAlive > 4 and not IsFactionLeader and I_TurnNumber >=  6` |
| at the end of the character's turn | +1 | 1% | `Trait Temperament < 4 and RemainingMPPercentage > 80 and Trait NaturalCharisma < 4 and Trait Reclusive < 4 and not EndedInSettlement and RandomPercent < 10` |
| at the end of the character's turn | +1 | 1% | `Trait Temperament < 4 and RemainingMPPercentage > 80 and Trait NaturalCharisma < 4 and Trait Reclusive < 4 and Trait RestlessSleeper > 1 and not EndedInSettlement and RandomPercent < 10` |

</details>

---

### Resists Local Culture

Appears on family members — generals, governors, leaders · pulls against [Resists Local Culture](/Tarnholm/ris-wiki/wiki/traits-r#resists-local-culture-low-roman-hybridization), [Embraced Local Culture](/Tarnholm/ris-wiki/wiki/traits-e#embraced-local-culture), [Embraced Local Culture](/Tarnholm/ris-wiki/wiki/traits-e#embraced-local-culture-high-roman-hybridization), [Refuses Local Culture](/Tarnholm/ris-wiki/wiki/traits-r#refuses-local-culture), [Adopted Local Culture](/Tarnholm/ris-wiki/wiki/traits-a#adopted-local-culture) · never on 13 of the cultures.

**Effects:** +1 Unrest, +1 Command

> Despite his time with the local 'civilised' people, this man holds strong to his roots. He sees the local customs, from their language to their feasts and temples, as completely strange. While he participates when necessary, he is often mocked and called a 'Barbarian' for his reluctance to fully integrate.

<details>
<summary>Cultures that never receive it (13)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 14 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +2 | 40% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness < 5 and HasResource aor_greek` |
| ending a turn in a settlement | +2 | 40% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness < 5 and HasResource aor_cretan` |
| ending a turn in a settlement | +2 | 40% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness < 5 and HasResource greece` |
| ending a turn in a settlement | +2 | 40% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness < 5 and HasResource aor_libyan` |
| ending a turn in a settlement | +2 | 40% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness < 5 and HasResource aor_macedonian` |
| ending a turn in a settlement | +2 | 40% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness < 5 and HasResource ptolemaic` |
| ending a turn in a settlement | +2 | 40% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness < 5 and HasResource homeland_epirote` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource aor_greek` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource aor_cretan` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource greece` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource aor_libyan` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource aor_macedonian` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource ptolemaic` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource homeland_epirote` |

</details>

---

### Resists Local Culture (Low Roman Hybridization)

Appears on family members — generals, governors, leaders · pulls against [Resists Local Culture](/Tarnholm/ris-wiki/wiki/traits-r#resists-local-culture), [Embraced Local Culture](/Tarnholm/ris-wiki/wiki/traits-e#embraced-local-culture), [Embraced Local Culture](/Tarnholm/ris-wiki/wiki/traits-e#embraced-local-culture-high-roman-hybridization), [Refuses Local Culture](/Tarnholm/ris-wiki/wiki/traits-r#refuses-local-culture), [Adopted Local Culture](/Tarnholm/ris-wiki/wiki/traits-a#adopted-local-culture) · never on 13 of the cultures.

**Effects:** +1 Unrest, +1 Command

> In public, this man loos uncomfortable with the local customs, but still tries his best to act dignified. However, in private, he follows his people old customs, with wild feasts, loud songs, and enough beer to drown an army. The locals nod politely when he’s around, but they whisper that he’s no more local than a wild boar.

<details>
<summary>Cultures that never receive it (13)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +2 | 40% | `Trait High_Roman_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Roman_Hybridization < 1 and Trait Selflessness < 5 and HasResource italy` |
| ending a turn in a settlement | +2 | 35% | `Trait High_Roman_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Roman_Hybridization < 1 and HasResource italy` |

</details>

---

### Resolute Governor

Appears on family members — generals, governors, leaders · **2** levels · pulls against [Weary Governor](/Tarnholm/ris-wiki/wiki/traits-w#weary-governor), [Rather Lazy](/Tarnholm/ris-wiki/wiki/traits-r#rather-lazy), [Preoccupied](/Tarnholm/ris-wiki/wiki/traits-p#preoccupied) · at most **30** characters may hold it · cannot fall back below level 3.

| Level | At points | Effects |
|---|---:|---|
| **Resolute Governor** | 2 | +1 Management |
| **Indefatigable Governor** | 4 | +2 Management, +1 Law |

<details>
<summary>What the game says at each level</summary>

**Resolute Governor** — This man’s dedication to his governorship is as unyielding as the sun’s rise. His tireless efforts have kept the wheels of governance turning smoothly, much to the relief of his citizens.

**Indefatigable Governor** — This man is tireless in his administrative duties, maintaining a pace that would exhaust even the most experienced bureaucrat. His energy is both admirable and slightly concerning to those who work under him, but the citizens under his rule seem happy to have him in charge of the city affairs.


</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait AttunedGovernor > 0 and Trait NaturalEnergy > 2 and Trait Passionate_Hunter < 1 and Trait Hunter_Governor < 1 and Trait Mighty_Hunter < 1 and Trait Heroic_Hunter < 1 and RemainingMPPercentage > 75` |

</details>

---

### Resourceful

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Ignorant](/Tarnholm/ris-wiki/wiki/traits-i#ignorant), [Bad Administrator](/Tarnholm/ris-wiki/wiki/traits-b#bad-administrator) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Resourceful** | 3 | +1 Command, +1 Movement Points |
| **Very Resourceful** | 8 | +1 Management, +1 Command, +2 Movement Points |
| **Extremely Resourceful** | 14 | +2 Management, +2 Command, +4 Movement Points |

<details>
<summary>What the game says at each level</summary>

**Resourceful** — This man's resourcefulness allows him to make the most out of limited resources, improvising solutions, using terrain and weather conditions to his advantage, overcoming challenges on the battlefield.

**Very Resourceful** — This general is a good problem solver, solving every challenge with clever tactics and creative solutions. He has a unique talent for making the impossible possible.

**Extremely Resourceful** — This general is a great problem solver, easily solving every challenge in from of him with genious and creative solutions. He has a unique talent for making the impossible possible.


</details>

Retinue whose arrival is tied to this trait: [Accountant](/Tarnholm/ris-wiki/wiki/ancillaries-a#accountant).

<details>
<summary>How it is gained — 5 triggers, on coming of age, at the end of the character's turn, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +4 | 3% | `Trait NaturalIntelligence > 2` |
| at the end of the character's turn | +1 | 5% | `not EndedInSettlement and InBarbarianLands and RandomPercent < 10 and Trait NaturalIntelligence > 2 and Trait Resourceful < 3 and Trait BadAdministrator < 1 and Trait BadCommander < 1 and Trait BadDisciplinarian < 1` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalIntelligence > 3 and RandomPercent < 10 and SettlementBuildingExists >= academy and Trait Ignorance < 1 and Trait Insane <= 1 and not RemasteredEducation and Trait TurnsAlive < 4` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalIntelligence > 3 and RandomPercent < 40 and SettlementBuildingExists >= academy and Trait Ignorance < 1 and Trait Insane <= 1 and RemasteredEducation and Trait TurnsAlive < 4` |
| at the end of the character's turn | +1 | 5% | `IsGeneral and Trait Supplies < 3 and Trait Bad_Logistics < 1` |

</details>

---

### Respectable Herds

Appears on family members — generals, governors, leaders · **5** levels · pulls against [Modest Herd Owner](/Tarnholm/ris-wiki/wiki/traits-m#modest-herd-owner) · cannot fall back below level 6 · never on 13 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Respectable Herds** | 10 | +4 Movement Points |
| **Enviable Herds** | 20 | +1 Influence |
| **Prosperous Herdsman** | 35 | +2 Influence |
| **Great Herdsman** | 55 | +3 Influence, +1 Farming, -1 Movement Points |
| **Boundless Herds** | 85 | +3 Influence, +2 Farming, -2 Movement Points |

<details>
<summary>What the game says at each level</summary>

**Respectable Herds** — This man’s herd is sizeable enough to draw some nods of approval from his peers. While not the biggest herd in town, it’s certainly respectable, and it brings him a decent amount of admiration. However, as his herd grows, so do the demands of managing it, leaving him with less time to indulge in his favorite pastime, cattle raiding. To increase his standing further, he’ll need to win battles or conquer cities, invest in infrastructure, or ensure his animals are well-cared-for during the cold months.

**Enviable Herds** — This man owns an enviable herd of livestock. It's size and quality of the livestock provide good quantities of milk, cheese, wool, hoof, horn and meat (to a lesser degree). Still, his herd is not particularly large in size, and while he is more influential as a smaller herd owner, he does not have as much influence as some of the other great herd owning aristocrats have. Having a herd this size involves a fair bit of management, so he is not as free go cattle raiding as aristocrats with smaller herds, though he is still more mobile than a larger herd owner. At the same time however, he no longer depends so heavily on cattle raiding to sustain his herding lifestyle, and the size of his herds increases the agricultural output of whatever province he governs.

**Prosperous Herdsman** — This man possesses great herds of livestock. It's great size, and prosperous quality of the livestock, provide bountiful quantities of milk, wool, cheese, hoof, horn and meat. Owning a herd this size denotes great personal wealth and prestige, and he is sure to have an influential voice because of this; only the greatest herd owners can boast greater herd sizes than his own. Having a herd this size involves a good deal of management, so he is not as free go cattle raiding as aristocrats with smaller herds. With such great herds however, he no longer depends on cattle raiding.

**Great Herdsman** — This man’s vast herds are a symbol of wealth and influence. His great livestock has brought him substantial prestige, but they have also tied him down, limiting his ability to roam far afield. Nonetheless, his animals’ productivity increases the agricultural output of any province he oversees. To maintain and grow his herds, he must continue to prove himself in battle and manage his lands wisely. Just don’t expect him to move quickly, as his animals need constant attention.

**Boundless Herds** — This man possesses boundless herds of livestock. It's size, and legendary quality of the livestock, provide endless quantities of milk, cheese, wool, hoof, horn and meat. Owning a herd this size denotes extreme personal wealth and prestige, and he is sure to have an irrefusable voice in every council because of this. Having a herd this size involves a great deal of management and, as such, he suffers a penalty on his movement. With such boundless herds, his days of cattle raiding are long gone, but the massive size of such herds increases the agricultural output of whatever province he governs.


</details>

<details>
<summary>Cultures that never receive it (13)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 49 triggers, ending a turn in a settlement, at the start of the character's turn, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `Trait NaturalCharisma > 2 and Trait Wealthy_Barbarian > 2 and Attribute Influence > 2 and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| at the start of the character's turn | +10 | 100% | `Trait LivestockHerds < 1 and Trait Modest_Herds < 1 and ( CultureType celtiberian or CultureType illyrian )` |
| when offered for adoption | +10 | 90% | `Trait LivestockHerds < 1 and Trait Modest_Herds < 1 and ( CultureType celtiberian or CultureType illyrian )` |
| lesser general offered for adoption | +10 | 90% | `Trait LivestockHerds < 1 and Trait Modest_Herds < 1 and ( CultureType celtiberian or CultureType illyrian )` |
| when offered for marriage | +10 | 90% | `Trait LivestockHerds < 1 and Trait Modest_Herds < 1 and ( CultureType celtiberian or CultureType illyrian )` |
| on coming of age | +10 | 90% | `Trait LivestockHerds < 1 and Trait Modest_Herds < 1 and ( CultureType celtiberian or CultureType illyrian )` |
| general devastates tile | +1 | 100% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| general devastates tile | +1 | 25% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| general devastates tile | +1 | 30% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian ) and Trait NaturalEnergy > 2` |
| general devastates tile | +1 | 5% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian ) and Trait NaturalEnergy > 2` |
| general devastates tile | +1 | 100% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian ) and Trait GoodRaider > 0` |
| general devastates tile | +1 | 25% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian ) and Trait GoodRaider > 0` |
| on capturing a settlement | +5 | 100% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| on capturing a settlement | +2 | 15% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| on capturing a settlement | +2 | 5% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| on capturing a settlement | +2 | 2% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| on capturing a settlement | +2 | 2% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| enslave population | +3 | 100% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| enslave population | +3 | 15% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| exterminate population | +5 | 100% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| exterminate population | +3 | 15% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| general devastates tile | +1 | 50% | `IsGeneral and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian ) and Trait NaturalIntelligence > 2` |
| when a building completes in the governed city | +2 | 100% | `SettlementBuildingFinished >= open_grazing_fields and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +1 | 40% | `SettlementBuildingFinished >= open_grazing_fields and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +2 | 10% | `SettlementBuildingFinished >= open_grazing_fields and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +5 | 100% | `SettlementBuildingFinished >= slope_herding and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +1 | 40% | `SettlementBuildingFinished >= slope_herding and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +2 | 10% | `SettlementBuildingFinished >= slope_herding and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +5 | 100% | `SettlementBuildingFinished >= nomadic_herding and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +1 | 40% | `SettlementBuildingFinished >= nomadic_herding and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +2 | 10% | `SettlementBuildingFinished >= nomadic_herding and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +5 | 100% | `SettlementBuildingFinished >= forest_grazing and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +1 | 40% | `SettlementBuildingFinished >= forest_grazing and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +2 | 10% | `SettlementBuildingFinished >= forest_grazing and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +5 | 100% | `SettlementBuildingFinished >= reed_harvesting and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +1 | 40% | `SettlementBuildingFinished >= reed_harvesting and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| when a building completes in the governed city | +2 | 10% | `SettlementBuildingFinished >= reed_harvesting and Trait LivestockHerds < 4 and IsGeneral and ( CultureType celtiberian or CultureType illyrian )` |
| after a battle | +2 | 100% | `WonBattle and IsGeneral and WasAttacker and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| after a battle | +1 | 25% | `WonBattle and IsGeneral and WasAttacker and Trait LivestockHerds < 4 and ( CultureType celtiberian or CultureType illyrian )` |
| at the end of the character's turn | +1 | 100% | `IsGeneral and Trait LivestockHerds < 4 and Trait Winter_Campaigning > 0 and ( CultureType celtiberian or CultureType illyrian ) and not InEnemyLands and not EndedInSettlement` |
| at the end of the character's turn | +3 | 10% | `IsGeneral and Trait LivestockHerds < 4 and Trait Winter_Campaigning > 0 and ( CultureType celtiberian or CultureType illyrian ) and not InEnemyLands and not EndedInSettlement` |
| at the end of the character's turn | +2 | 5% | `IsGeneral and Trait LivestockHerds < 4 and Trait Winter_Campaigning > 0 and ( CultureType celtiberian or CultureType illyrian ) and not InEnemyLands and not EndedInSettlement` |
| ending a turn in a settlement | +5 | 100% | `IsGeneral and Trait LivestockHerds < 4 and GovernorBuildingExists >= enclosures and ( CultureType celtiberian or CultureType illyrian )` |
| ending a turn in a settlement | +2 | 10% | `IsGeneral and Trait LivestockHerds < 4 and GovernorBuildingExists >= enclosures and ( CultureType celtiberian or CultureType illyrian )` |
| ending a turn in a settlement | +5 | 100% | `IsGeneral and Trait LivestockHerds < 4 and GovernorBuildingExists >= open_grazing_fields and ( CultureType celtiberian or CultureType illyrian )` |
| ending a turn in a settlement | +2 | 10% | `IsGeneral and Trait LivestockHerds < 4 and GovernorBuildingExists >= open_grazing_fields and ( CultureType celtiberian or CultureType illyrian )` |
| ending a turn in a settlement | +5 | 100% | `IsGeneral and Trait LivestockHerds < 4 and GovernorBuildingExists >= slope_herding and ( CultureType celtiberian or CultureType illyrian )` |
| ending a turn in a settlement | +2 | 10% | `IsGeneral and Trait LivestockHerds < 4 and GovernorBuildingExists >= slope_herding and ( CultureType celtiberian or CultureType illyrian )` |
| ending a turn in a settlement | +1 | 10% | `IsGeneral and Trait LivestockHerds < 4 and ( HasResource Farm14 or HasResource Farm13 or HasResource Farm12 or HasResource Farm11 or HasResource Farm10 or HasResource Farm9 or HasResource livestock ) and ( CultureType ce…` |

</details>

---

### Respectful Wife

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Incompetent Wife](/Tarnholm/ris-wiki/wiki/traits-i#incompetent-wife) · cannot fall back below level 4 · never on 19 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Respectful Wife** | 8 | -1 Unrest |
| **Reverential Wife** | 12 | +1 Influence, -1 Unrest |
| **Highly Reverential Wife** | 20 | +2 Influence, -2 Unrest |

<details>
<summary>What the game says at each level</summary>

**Respectful Wife** — This man's wife belongs to the group of specialists women who are in charge of the intergenerational transmission of social memory and cultural patterns in her community. Reminding the feats of the local heroes and ancestors through ritual scenes is some of the functions expected of her.

**Reverential Wife** — This man's wife belongs to the group of specialists women who are in charge of the intergenerational transmission of social memory and cultural patterns in her community. Reminding the feats of the local heroes and ancestors through ritual scenes is some of the functions expected of her.

**Highly Reverential Wife** — This man's wife belongs to the group of specialists women who are in charge of the intergenerational transmission of social memory and cultural patterns in her community. Reminding the feats of the local heroes and ancestors through ritual scenes is some of the functions expected of her.


</details>

<details>
<summary>Cultures that never receive it (19)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 10 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +8 | 100% | `IsGeneral and CultureType celtiberian and Trait Communal_Memory_Bad < 1 and Trait Communal_Memory_Good < 1 and Trait WifeFamilyWealth > 0` |
| at the end of the character's turn | +1 | 2% | `IsGeneral and CultureType celtiberian and Trait Communal_Memory_Bad > 0 and Trait WifeFamilyWealth > 1 and Trait WifeFamilyWealth < 4` |
| at the end of the character's turn | +1 | 2% | `IsGeneral and CultureType celtiberian and Trait Communal_Memory_Bad < 2 and Trait Communal_Memory_Good < 3 and Trait WifeFamilyWealth = 4` |
| at the end of the character's turn | +1 | 2% | `IsGeneral and CultureType celtiberian and Trait Communal_Memory_Good < 3 and Trait WifeFamilyWealth = 5` |
| at the end of the character's turn | +1 | 4% | `IsGeneral and CultureType celtiberian and Trait Communal_Memory_Bad < 2 and Trait Communal_Memory_Good < 3 and Trait WifeFamilyWealth = 6` |
| at the end of the character's turn | +1 | 1% | `IsGeneral and CultureType celtiberian and Trait Communal_Memory_Bad < 2 and Trait Communal_Memory_Good < 3 and Trait WifelyStats = 3` |
| at the end of the character's turn | +1 | 3% | `IsGeneral and CultureType celtiberian and Trait Communal_Memory_Bad < 2 and Trait Communal_Memory_Good < 3 and ( Trait WifelyStats = 4 or Trait WifelyStats = 5 )` |
| at the end of the character's turn | +1 | 3% | `IsGeneral and CultureType celtiberian and Trait Communal_Memory_Good < 3 and Trait WifelyStats = 6` |
| at the end of the character's turn | +1 | 1% | `IsGeneral and CultureType celtiberian and Trait Communal_Memory_Bad < 2 and Trait Communal_Memory_Good < 3 and Trait WifelyStats = 7` |
| at the end of the character's turn | +1 | 4% | `IsGeneral and CultureType celtiberian and Trait Communal_Memory_Bad < 2 and Trait Communal_Memory_Good < 3 and Trait WifelyStats = 8` |

</details>

---

### Restitutor Troiae

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence

> The fates have spoken! By capturing Mysia, this noble Roman has restored the birthplace of our ancestors. The land where Aeneas fled from the trickery of the Graeculi is once again in rightful hands. Rome's destiny, forged in the fires of Troy, is one step closer to completion. The gods smile upon us, just as Minerva did upon Aeneas when she blessed him with the palladium. Now, our empire is set to be the greatest of all time!

<details>
<summary>How it is gained — 1 trigger, on capturing a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on capturing a settlement | +1 | 100% | `SettlementName Adramyttion and Trait Mysia_Captured < 1 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |

</details>

---

### Restless Sleeper

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Deep Sleeper](/Tarnholm/ris-wiki/wiki/traits-d#deep-sleeper), [Vigilant Watcher](/Tarnholm/ris-wiki/wiki/traits-v#vigilant-watcher) · at most **6** characters may hold it · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Restless Sleeper** | 2 | -1 Management, -1 Hit Points |
| **Fractured Mind** | 4 | -2 Management, -1 Hit Points, -1 Troop Morale |
| **Broken Mind** | 6 | -3 Management, -2 Hit Points, -2 Troop Morale |

<details>
<summary>What the game says at each level</summary>

**Restless Sleeper** — This man conscience is troubled by the actions he has undertaken. The goals may justify what he did, but his nights are haunted by the faces of the innocent dead, leaving him exhausted and distracted by day.

**Fractured Mind** — Long nights without sleep, terrible sights, or burdens too great have begun to take their toll. This man speaks less to his officers and more to shadows.

**Broken Mind** — The man has descended into a deep and dangerous instability. He trusts no one, punishes imagined abuses, and his orders contradict each other. Every campaign is a struggle under his madness.


</details>

<details>
<summary>How it is gained — 8 triggers, exterminate population</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| exterminate population | +1 | 15% | `Trait Selflessness = 3 and CharacterIsLocal and Trait RestlessSleeper < 3` |
| exterminate population | +1 | 5% | `Trait Selflessness = 3 and CharacterIsLocal and Trait RestlessSleeper < 3` |
| exterminate population | +1 | 30% | `Trait Selflessness = 4 and CharacterIsLocal and Trait RestlessSleeper < 3` |
| exterminate population | +1 | 20% | `Trait Selflessness = 4 and CharacterIsLocal and Trait RestlessSleeper < 3` |
| exterminate population | +1 | 10% | `Trait Selflessness = 4 and CharacterIsLocal and Trait RestlessSleeper < 3` |
| exterminate population | +1 | 40% | `Trait Selflessness = 5 and CharacterIsLocal and Trait RestlessSleeper < 3` |
| exterminate population | +1 | 20% | `Trait Selflessness = 5 and CharacterIsLocal and Trait RestlessSleeper < 3` |
| exterminate population | +1 | 10% | `Trait Selflessness = 5 and CharacterIsLocal and Trait RestlessSleeper < 3` |

</details>

---

### Restrained

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Gourmet of Life](/Tarnholm/ris-wiki/wiki/traits-g#gourmet-of-life) · cannot fall back below level 2 · never on 3 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Restrained** | 2 | -1 Influence, +10 Bribe Resistance |
| **Cold Manner** | 3 | -2 Influence, +20 Bribe Resistance |
| **Stoic** | 6 | -3 Influence, +30 Bribe Resistance |

<details>
<summary>What the game says at each level</summary>

**Restrained** — A person who seldom allows his emotions to surface, making him seem aloof and distant. He prefers frugality over bribery. Naturally, people hate him for it

**Cold Manner** — This man's cold manner can be an asset to a leader, as he allows little to disturb his composure.

**Stoic** — No matter what the nature of the problem is, this man is usually the most calm during a crisis. This can often make him appear uncaring.


</details>

<details>
<summary>Cultures that never receive it (3)</summary>

[Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

Retinue whose arrival is tied to this trait: [Antipater of Tarsus](/Tarnholm/ris-wiki/wiki/ancillaries-a#antipater-of-tarsus), [Ariston of Chios](/Tarnholm/ris-wiki/wiki/ancillaries-a#ariston-of-chios), [Cleanthes of Assos](/Tarnholm/ris-wiki/wiki/ancillaries-c#cleanthes-of-assos), [Critolaus of Phaselis](/Tarnholm/ris-wiki/wiki/ancillaries-c#critolaus-of-phaselis), [Diogenes of Babylon](/Tarnholm/ris-wiki/wiki/ancillaries-d#diogenes-of-babylon), [Dionysius of Cyrene](/Tarnholm/ris-wiki/wiki/ancillaries-d#dionysius-of-cyrene), [Persaeus of Citium](/Tarnholm/ris-wiki/wiki/ancillaries-p#persaeus-of-citium), [Sphaerus of Borysthenes](/Tarnholm/ris-wiki/wiki/ancillaries-s#sphaerus-of-borysthenes).

<details>
<summary>How it is gained — 12 triggers, on coming of age, ending a turn in a settlement, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 10% | `FatherTrait Epicurean >= 1` |
| on coming of age | +1 | 20% | `FatherTrait Stoic >= 1` |
| on coming of age | +1 | 2% | always |
| ending a turn in a settlement | +1 | 1% | `RemainingMPPercentage = 100 and SettlementBuildingExists = governors_house and RandomPercent < 10 and Trait NaturalIntelligence < 4 and ( Trait Wealthy < 3 or Trait Wealthy_Barbarian < 3 )` |
| at the end of the character's turn | +1 | 1% | `not EndedInSettlement and RemainingMPPercentage > 80 and InBarbarianLands and RandomPercent < 10 and Trait NaturalIntelligence > 3` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalIntelligence > 2 and RandomPercent < 40 and SettlementBuildingExists >= scriptorium and Trait Ignorance < 1 and Trait Insane <= 1 and not RemasteredEducation and Trait TurnsAlive < 5` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalIntelligence > 2 and RandomPercent < 40 and SettlementBuildingExists >= scriptorium and Trait Ignorance < 1 and Trait Insane <= 1 and RemasteredEducation and Trait TurnsAlive < 5` |
| at the end of the character's turn | +1 | 1% | `Trait Stoic >= 1` |
| at the end of the character's turn | +1 | 5% | `Trait SpoilsPatriot > 0` |
| at the end of the character's turn | +1 | 15% | `Trait SpoilsIncorruptible > 0` |
| ending a turn in a settlement | +1 | 1% | `Trait Supplies > 1 and IsUnderSiege and Trait LogisticalSkill < 2 and Trait Resourceful < 2 and Trait GeneralExperience < 5` |
| at the end of the character's turn | +1 | 1% | `IsGeneral and Trait Supplies < 3 and Trait Bad_Logistics < 1` |

</details>

---

### Returned Mercenary

Appears on family members — generals, governors, leaders · pulls against [Unsuccessful Mercenary](/Tarnholm/ris-wiki/wiki/traits-u#unsuccessful-mercenary) · never on 16 of the cultures.

**Effects:** +1 Influence, +2 Line of Sight, +2 Movement Points

> Years of successful service as a mercenary under one of the foreign powers of the Mediterranean have made this man wealthy and powerful. After the service, he rejected the offers of land grants, instead opting to return home in glory. His deeds have brought great honour to himself, his retinue and his clan!

<details>
<summary>Cultures that never receive it (16)</summary>

[Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 7 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 5% | `CultureType celtiberian and Trait Adequate_Warrior_Values < 1 and Trait Demonstrated_Warrior_Values < 1` |
| when offered for marriage | +1 | 10% | `CultureType celtiberian and Trait Adequate_Warrior_Values < 1 and Trait Demonstrated_Warrior_Values < 1` |
| when offered for adoption | +1 | 5% | `CultureType celtiberian and Trait Adequate_Warrior_Values < 1 and Trait Demonstrated_Warrior_Values < 1` |
| lesser general offered for adoption | +1 | 10% | `CultureType celtiberian and Trait Adequate_Warrior_Values < 1 and Trait Demonstrated_Warrior_Values < 1` |
| when offered for marriage | +1 | 5% | `CultureType iberian` |
| when offered for adoption | +1 | 5% | `CultureType iberian` |
| lesser general offered for adoption | +1 | 5% | `CultureType iberian` |

</details>

---

### Returning Megas Alexandros

Appears on family members — generals, governors, leaders · pulls against [Episkopos Alexandrou](/Tarnholm/ris-wiki/wiki/traits-e#episkopos-alexandrou) · at most **1** character may hold it.

**Effects:** no stat effects

> Strategos!\n\nNow that we have captured Alexandreia and have in our possession the remains of our ancestor, Megas Alexandros, we may return his body to our ancestral burial grounds at Aigai as was always the intent of our ancestors. The final break between the Seleukos and Ptolemaios came when the latter, in one of the most fiendish acts in their notorious history, seized the magnificent funeral carriage and the body of Alexandros, as it was on its journey from Babylon to Makedonia. They then brought it to Alexandreia, where the remains are still shown today in a glass sarcophagus, like some giant insect encased in amber and put on display in this city much as a gaudy piece of jewelry around the neck of a woman of ill repute would be.\n\nYou will gain great honor and glory if you destroy the tomb itself, spend a season preparing the body of Alexandros for the long journey, and, returning to Pella, remain there for a season, bringing the body along for its proper burial next to the father and ancestors of Alexandros.

<details>
<summary>How it is gained — 1 trigger, on capturing a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on capturing a settlement | +1 | 100% | `IsGeneral and SettlementName Alexandria and FactionType antigonid and Trait MakedonianAlexanderTombMission < 1 and Trait MakedonianAlexandrosReturned < 1` |

</details>

---

### Returning Megas Alexandros (SeleukidAlexanderTombMission)

Appears on family members — generals, governors, leaders · pulls against [Episkopos Alexandrou](/Tarnholm/ris-wiki/wiki/traits-e#episkopos-alexandrou-seleukidalexandrosreturned) · at most **1** character may hold it.

**Effects:** no stat effects

> Strategos!\n\nNow that we have captured Alexandreia and have in our possession the remains of our ancestor, Megas Alexandros, we may return his body to Aigai as was always the intent of our ancestors. The final break between the Seleukos and Ptolemaios came when the latter, in one of the most fiendish acts in their notorious history, seized the magnificent funeral carriage and the body of Alexandros, as it was on its journey from Babylon to Aigai. They then brought it to Alexandreia, where the remains are still shown today in a glass sarcophagus, like some giant insect encased in amber and put on display in this city much as a gaudy piece of jewelry around the neck of a woman of ill repute would be.\n\nYou will gain great honor and glory if you spend a season preparing the body of Alexandros for the long journey, and, having captured Pella, go to that city and remain for a season, bringing the body along for its proper burial next to the father and ancestors of Alexandros.

<details>
<summary>How it is gained — 1 trigger, on capturing a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on capturing a settlement | +1 | 100% | `IsGeneral and SettlementName Alexandria and FactionType seleucid and Trait SeleukidAlexanderTombMission < 1 and Trait SeleukidAlexandrosReturned < 1` |

</details>

---

### Reverent

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Irreverent](/Tarnholm/ris-wiki/wiki/traits-i#irreverent), [Faithless](/Tarnholm/ris-wiki/wiki/traits-f#faithless) · cannot fall back below level 2 · never on 1 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Reverent** | 1 | +1 Local Popularity |
| **Respectful of the Gods** | 4 | +2 Local Popularity |
| **Pious** | 8 | +3 Local Popularity |
| **Devoted to the Gods** · epithet _the Holy_ | 12 | +1 Influence, +4 Local Popularity, -1 Troop Morale, -1 Command |

<details>
<summary>What the game says at each level</summary>

**Reverent** — This man is openly religious and respectful of the Gods, always ensuring that the proper rituals are done.

**Respectful of the Gods** — This man is respectful of the Gods and seeks the advice of priests before making major decisions.

**Pious** — This man has deep and genuinely held religious convictions, and has a genuine respect for the priesthood and the advice they give him.

**Devoted to the Gods** — This man has extremely strong religious convictions, and obeys all its rules or principles. He's a pious follower of his faith, never missing his prayers, and spending most of his time in temples. This makes it extremely difficult to lead armies when every single omen, prayer and ritual has to be followed...


</details>

<details>
<summary>Cultures that never receive it (1)</summary>

[Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern)

</details>

Retinue whose arrival is tied to this trait: [Apocalyptic Preacher](/Tarnholm/ris-wiki/wiki/ancillaries-a#apocalyptic-preacher), [Aramaic Ascetic](/Tarnholm/ris-wiki/wiki/ancillaries-a#aramaic-ascetic), [Augur](/Tarnholm/ris-wiki/wiki/ancillaries-a#augur), [Barber of the Gods](/Tarnholm/ris-wiki/wiki/ancillaries-b#barber-of-the-gods), [Carthaginian High Priest](/Tarnholm/ris-wiki/wiki/ancillaries-c#carthaginian-high-priest), [Carthaginian High Priestess](/Tarnholm/ris-wiki/wiki/ancillaries-c#carthaginian-high-priestess), [Carthaginian Priestess](/Tarnholm/ris-wiki/wiki/ancillaries-c#carthaginian-priestess), [Druid](/Tarnholm/ris-wiki/wiki/ancillaries-d#druid), [Druid](/Tarnholm/ris-wiki/wiki/ancillaries-d#druid-druid2), [Etruscan Chief Priest](/Tarnholm/ris-wiki/wiki/ancillaries-e#etruscan-chief-priest), [Etruscan Chief Priest](/Tarnholm/ris-wiki/wiki/ancillaries-e#etruscan-chief-priest-etruscan-chief-priest2), [Etruscan Chief Priest](/Tarnholm/ris-wiki/wiki/ancillaries-e#etruscan-chief-priest-etruscan-chief-priest3), and 76 more.

<details>
<summary>How it is gained — 37 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| when offered for adoption | +1 | 3% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +1 | 20% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| ending a turn in a settlement | +1 | 2% | `RemainingMPPercentage = 100 and SettlementBuildingExists >= awesome_temple and RandomPercent < 40` |
| on coming of age | +1 | 2% | always |
| on coming of age | +1 | 3% | `Trait NaturalIntelligence < 4` |
| on coming of age | +1 | 4% | `CultureType egyptian` |
| on coming of age | +1 | 10% | `CultureType carthaginian` |
| on coming of age | +2 | 15% | `CultureType carthaginian and Trait Ignorance < 1 and Trait Scholarly < 1 and Trait Unschooled < 1 and Trait NaturalIntelligence > 3` |
| character damaged by disaster | +1 | 80% | `RandomPercent < 5` |
| on surviving an assassination attempt | +1 | 3% | always |
| when a building completes in the governed city | +1 | 100% | `GovernorInResidence and SettlementBuildingFinished >= temple` |
| on holding games | +1 | 1% | `not CultureType roman` |
| when offered for adoption | +1 | 10% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |
| lesser general offered for adoption | +1 | 10% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |
| when offered for marriage | +1 | 10% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |
| on coming of age | +1 | 15% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and Trait Being…` |
| when offered for adoption | +2 | 20% | `FactionType carthage and FactionLeaderTrait BeingPhoenician > 0` |
| when offered for marriage | +2 | 20% | `FactionType carthage and FactionLeaderTrait BeingPhoenician > 0` |
| lesser general offered for adoption | +2 | 20% | `FactionType carthage` |
| when offered for adoption | +2 | 10% | `( FactionType illyrian_kingdom or FactionType ardiaei or FactionType labeatae )` |
| when offered for marriage | +2 | 10% | `( FactionType illyrian_kingdom or FactionType ardiaei or FactionType labeatae )` |
| lesser general offered for adoption | +2 | 10% | `( FactionType illyrian_kingdom or FactionType ardiaei or FactionType labeatae )` |
| accept bribe | +2 | 10% | `( FactionType illyrian_kingdom or FactionType ardiaei or FactionType labeatae ) and Trait ReligionAssigned < 1` |
| at the start of the character's turn | +2 | 10% | `( FactionType illyrian_kingdom or FactionType iapodes or FactionType ardiaei or FactionType labeatae ) and Trait ReligionAssigned < 1` |
| accept bribe | +2 | 10% | `FactionType histri and Trait ReligionAssigned < 1` |
| at the start of the character's turn | +2 | 10% | `FactionType histri and Trait ReligionAssigned < 1` |
| accept bribe | +2 | 10% | `FactionType liburni and Trait ReligionAssigned < 1` |
| at the start of the character's turn | +2 | 10% | `FactionType liburni and Trait ReligionAssigned < 1` |
| accept bribe | +2 | 5% | `FactionType dardania and Trait ReligionAssigned < 1` |
| at the start of the character's turn | +2 | 5% | `FactionType dardania and Trait ReligionAssigned < 1` |
| accept bribe | +2 | 5% | `( FactionType delmatae or FactionType daesitiates or FactionType iapodes ) and Trait ReligionAssigned < 1` |
| at the start of the character's turn | +2 | 5% | `( FactionType delmatae or FactionType daesitiates or FactionType iapodes ) and Trait ReligionAssigned < 1` |
| at the end of the character's turn | +1 | 20% | `IsGeneral and FactionLeaderTrait Artemis_Patron > 0` |
| on coming of age | +2 | 15% | `FactionType carthage and FatherTrait Carthaginian_Aristocrat = 1` |
| ending a turn in a settlement | +1 | 80% | `FactionType carthage and Trait Astarte_Officer = 1` |
| at the end of the character's turn | +1 | 2% | `Trait TurnsAlive > 5 and RandomPercent < 20` |

</details>

---

### Rhegian

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Rhegium_

> This man is from Rhegium, a once prosperous city controlling the Strait of Messina brought low after the sack by Dionysios I of Syracuse in 387 BC. Its inhabitants became famous for their proverbial cowardice: The saying "More cowardly than Rhegians" was often used in ancient Greece.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 15 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = athens and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = athens and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = athens and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = syracuse and RandomPercent < 4` |
| when offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = syracuse and RandomPercent < 4` |
| lesser general offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = syracuse and RandomPercent < 4` |
| when offered for marriage | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = seleucid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = seleucid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = seleucid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = ptolemaic and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = ptolemaic and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = ptolemaic and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = antigonid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = antigonid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhegium = antigonid and RandomPercent < 3` |

</details>

---

### Rhodetan

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Rhode_

> This man is from Rhode, a Massaliote colony on the Iberian coastline where the Artemis of Ephesos is worshipped.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 18 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = athens and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = athens and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = athens and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = syracuse and RandomPercent < 4` |
| when offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = syracuse and RandomPercent < 4` |
| lesser general offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = syracuse and RandomPercent < 4` |
| when offered for marriage | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = seleucid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = seleucid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = seleucid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = ptolemaic and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = ptolemaic and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = ptolemaic and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = antigonid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = antigonid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Rhode = antigonid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType emporion and Trait GreekCityAssigned < 1 and RandomPercent < 10 and I_SettlementOwner Rhode = emporion` |
| when offered for adoption | +1 | 100% | `FactionType emporion and Trait GreekCityAssigned < 1 and RandomPercent < 10 and I_SettlementOwner Rhode = emporion` |
| lesser general offered for adoption | +1 | 100% | `FactionType emporion and Trait GreekCityAssigned < 1 and RandomPercent < 10 and I_SettlementOwner Rhode = emporion` |

</details>

---

### Rhodian

Appears on family members — generals, governors, leaders · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** +1 Influence · grants the epithet _of Rhodes_

> This man is a citizen of Rhodes. Rhodes is a maritime, commercial and cultural centre that is famous for schools of philosophy, science, literature and especially rhetoric. Its glory is best demonstrated by the imposing Colossus of Rhodes.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Rhydakos Apollonian

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Apollonia Rhyndakos_

> This man is from Apollonia on the Rhyndakos, located in western Bithynia. Well known for its Attalid connections, it still won the favour of the wizard and his donkey, and its people also made up a Milesian foundation myth, so who cares about historical accuracy.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 12 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Adramyttion = athens and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Adramyttion = athens and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Adramyttion = athens and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Kieros = seleucid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Kieros = seleucid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Kieros = seleucid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Kieros = ptolemaic and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Kieros = ptolemaic and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Kieros = ptolemaic and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Kieros = antigonid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Kieros = antigonid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Kieros = antigonid and RandomPercent < 3` |

</details>

---

### Riditae

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Riditian_

> This man hails from the Riditae, the tribe inhabiting the major Delmatian city of Rider. It lies west of Salona and south of Promona and is thus well connected to Delmatian and Illyrian trade routes.

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Right to celebrate in Carthage!

Appears on family members — generals, governors, leaders · pulls against [Triumphal Procession](/Tarnholm/ris-wiki/wiki/traits-t#triumphal-procession).

**Effects:** +10 Movement Points

> Rejoice great General! Thanks to your great victory in the previous military campaign against our hated foes, you and your victorious army have won the right to triumphantly walk throught the streets of our beautiful and splendid Carthage.

<details>
<summary>How it is gained — 10 triggers, on capturing a settlement, character selected (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on capturing a settlement | +1 | 100% | `SettlementName Syracuse and FactionType carthage and Trait SyracuseConqueror < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Capua and FactionType carthage and Trait CapuaConqueror < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Tarentum and FactionType carthage and Trait TarasConqueror < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Massalia and FactionType carthage and Trait MassaliaConqueror < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Cirta and FactionType carthage and Trait CirtaConqueror < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Thugga and FactionType carthage and Trait ThuggaConqueror < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Rome and FactionType carthage and Trait CarthageCapturedRoma < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Athens and FactionType carthage and Trait CapturedAthenai < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Tyre and FactionType carthage and Trait CapturedPhoenicia < 1` |
| character selected | loses1 | 100% | `IsGeneral and Trait Triumphal_Right = 1 and DistanceCapital < 3` |

</details>

---

### Risk Taker

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Chancer](/Tarnholm/ris-wiki/wiki/traits-c#chancer) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Risk Taker** | 2 | -1 Attack |
| **Stupid Risk Taker** | 4 | -2 Attack |
| **Over-Optimistic** | 8 | -3 Attack |

<details>
<summary>What the game says at each level</summary>

**Risk Taker** — This man has a habit of taking risks when attacking. Unfortunately, he rarely makes an accurate risk assessment. His war council meetings now feature a dedicated scribe whose sole job is recording terrible ideas for posterity.

**Stupid Risk Taker** — This man's taste for launching risky attacks has not paid off in the past, and shows little signs of starting to now… His definition of a "calculated risk" is counting how many soldiers might survive his latest charge. His own officers have started writing their memoirs titled "I Told Him Not To, But..."

**Over-Optimistic** — This man can turn almost suicidal attacks into certain mass suicides. His men, or the survivors, are certain that he lacks any real ability to lead. His pre-battle speeches often include phrases like "The gods will probably help!" and "How hard could dying be?"


</details>

<details>
<summary>How it is gained — 7 triggers, after a battle, on coming of age (2 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| after a battle | loses1 | 100% | `WasAttacker and IsGeneral and WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and Toggled gradual trait loss and Trait BadRiskyAttacker > 0` |
| after a battle | +1 | 25% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and not Toggled gradual trait loss` |
| after a battle | +1 | 25% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and Toggled gradual trait loss and Trait GoodRiskyAttacker = 0` |
| after a battle | loses2 | 100% | `WasAttacker and IsGeneral and WonBattle and BattleSuccess = crushing and BattleOdds <= 0.20 and Toggled gradual trait loss and Trait BadRiskyAttacker > 0` |
| after a battle | +1 | 30% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds <= 0.16 and not Toggled gradual trait loss` |
| after a battle | +1 | 20% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds <= 0.16 and Toggled gradual trait loss and Trait GoodRiskyAttacker = 0` |
| on coming of age | +1 | 5% | always |

</details>

---

### Rite of Passage

Appears on family members — generals, governors, leaders · pulls against [Iberian Adult](/Tarnholm/ris-wiki/wiki/traits-i#iberian-adult), [Exceptional Iberian Adult](/Tarnholm/ris-wiki/wiki/traits-e#exceptional-iberian-adult) · never on 19 of the cultures.

**Effects:** -1 Influence, -1 Command, -100 Movement Points

> This coastal Iberian has begun his rite of passage in Iberia. He will not achieve adulthood until he completes it. This rite will involve three things: first, the slaying of a wolf on the hunt; second, being taught to ride and hunt a deer from horseback; and finally, being taught to fight and bear arms.

<details>
<summary>Cultures that never receive it (19)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 1 trigger, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `CultureType iberian` |

</details>

---

### Rites of Passage

Appears on family members — generals, governors, leaders · pulls against [Demonstrated Warrior Values](/Tarnholm/ris-wiki/wiki/traits-d#demonstrated-warrior-values), [Excellent Warrior Values](/Tarnholm/ris-wiki/wiki/traits-e#excellent-warrior-values), [Ignored Warrior Values](/Tarnholm/ris-wiki/wiki/traits-i#ignored-warrior-values) · never on 19 of the cultures.

**Effects:** no stat effects

> This man's community hopes that this youth will be able to adopt an agonistic ethic, live according to the heroic values, and thus become a virtuous man. It is time for this young man to face the rites of passage of his community, typical of children who leave the comfortable embrace of their home to become men and transit to the adult community.

<details>
<summary>Cultures that never receive it (19)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 1 trigger, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `CultureType celtiberian` |

</details>

---

### Rivals Prone to Misfortunes

Appears on family members — generals, governors, leaders · pulls against [Political Enemies](/Tarnholm/ris-wiki/wiki/traits-p#political-enemies) · at most **6** characters may hold it · never on 13 of the cultures.

**Effects:** +1 Influence

> In a series of totally unrelated and absolutely not suspicious events, most of this man’s political enemies have mysteriously died. Some with multiple stab wounds in their back, some with badly cooked food (surely not poisoned), some even slipped from their roof while having their hands tied. Now, he has more room to breathe, since his remaining enemies have either decided to completely retire from politics or simply chosen to stay away from public life...

<details>
<summary>Cultures that never receive it (13)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +3 | 1% | `IsGeneral and Trait Political_Enemies = 1 and Trait Selflessness < 4 and Trait Prim < 2 and Trait NaturalIntelligence > 3` |
| at the end of the character's turn | +5 | 1% | `IsGeneral and Trait Political_Enemies = 2 and Trait Selflessness < 4 and Trait Prim < 2 and Trait NaturalIntelligence > 3` |

</details>

---

### Roman Culture

Appears on every character, agents included · **3** levels · pulls against Greek Culture, [Egyptian Culture](/Tarnholm/ris-wiki/wiki/traits-e#egyptian-culture), [Anatolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#anatolian-culture), [Mesopotamian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mesopotamian-culture), [Germanic Culture](/Tarnholm/ris-wiki/wiki/traits-g#germanic-culture), [Celtic Culture](/Tarnholm/ris-wiki/wiki/traits-c#celtic-culture), [Iberian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iberian-culture), [Scythian Culture](/Tarnholm/ris-wiki/wiki/traits-s#scythian-culture), [Thracian Culture](/Tarnholm/ris-wiki/wiki/traits-t#thracian-culture), [Illyrian Culture](/Tarnholm/ris-wiki/wiki/traits-i#illyrian-culture), [Phoenician Culture](/Tarnholm/ris-wiki/wiki/traits-p#phoenician-culture), [Libyan Culture](/Tarnholm/ris-wiki/wiki/traits-l#libyan-culture), [Indian](/Tarnholm/ris-wiki/wiki/traits-i#indian), [Iranian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iranian-culture), [Armenian Roots](/Tarnholm/ris-wiki/wiki/traits-a#armenian-roots), [Arab Roots](/Tarnholm/ris-wiki/wiki/traits-a#arab-roots), [Judaean Roots](/Tarnholm/ris-wiki/wiki/traits-j#judaean-roots), [Ethiopian Roots](/Tarnholm/ris-wiki/wiki/traits-e#ethiopian-roots), [Baltic Roots](/Tarnholm/ris-wiki/wiki/traits-b#baltic-roots), [Assyrian Roots](/Tarnholm/ris-wiki/wiki/traits-a#assyrian-roots), [Caucasian Roots](/Tarnholm/ris-wiki/wiki/traits-c#caucasian-roots), [Mysian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mysian-culture), [Lydian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lydian-culture), [Carian Culture](/Tarnholm/ris-wiki/wiki/traits-c#carian-culture), [Lycian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycian-culture), [Pamphylian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pamphylian-culture), [Pisidian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pisidian-culture), [Phrygian Culture](/Tarnholm/ris-wiki/wiki/traits-p#phrygian-culture), [Paphlagonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paphlagonian-culture), [Lycaonian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycaonian-culture), [Isaurian Culture](/Tarnholm/ris-wiki/wiki/traits-i#isaurian-culture), [Cilician](/Tarnholm/ris-wiki/wiki/traits-c#cilician), [Cappadocian Culture](/Tarnholm/ris-wiki/wiki/traits-c#cappadocian-culture), [Bithynian Culture](/Tarnholm/ris-wiki/wiki/traits-b#bithynian-culture), [Paeonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paeonian-culture), [Triballian Culture](/Tarnholm/ris-wiki/wiki/traits-t#triballian-culture), [Venetic Roots](/Tarnholm/ris-wiki/wiki/traits-v#venetic-roots), [Delmato-Pannonian Roots](/Tarnholm/ris-wiki/wiki/traits-d#delmato-pannonian-roots), [Dardanian Roots](/Tarnholm/ris-wiki/wiki/traits-d#dardanian-roots), [Liburnian Roots](/Tarnholm/ris-wiki/wiki/traits-l#liburnian-roots), [Makedonian Culture](/Tarnholm/ris-wiki/wiki/traits-m#makedonian-culture) · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Roman Culture** | 1 | +1 [Italic](/Tarnholm/ris-wiki/wiki/religions-italic) belief |
| **True Roman** | 8 | +1 Command, +1 [Italic](/Tarnholm/ris-wiki/wiki/religions-italic) belief |
| **Respected Roman** | 16 | +1 Command, +10 Bribe Resistance, +1 [Italic](/Tarnholm/ris-wiki/wiki/religions-italic) belief |

<details>
<summary>What the game says at each level</summary>

**Roman Culture** — This man is Roman by birth, and if there’s one thing he’s sure of, it’s that all roads lead to wherever he’s in charge. Whether he’s building aqueducts or conquering neighbours, he’s got the will and the ability to impose Latin on anyone.

**True Roman** — This man exhibits the qualities of a true Roman. He walks with the confidence of someone who expects to be consul one day, and his toga is always freshly laundered. His virtues are as Roman as aqueducts and complaining about Gauls.

**Respected Roman** — In Rome, respect doesn’t come easy, but this man has it. Whether it’s holding office, making speeches, or waving to the plebs, he’s the kind of person everyone loves to follow. He's respected by senators, feared by barbarians, and always first in line at the bathhouse.


</details>

Retinue whose arrival is tied to this trait: [Iunius Pennus](/Tarnholm/ris-wiki/wiki/ancillaries-i#iunius-pennus), [Titus Livius](/Tarnholm/ris-wiki/wiki/ancillaries-t#titus-livius).

<details>
<summary>How it is gained — 11 triggers, agent created, on coming of age, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 100% | `AgentType = diplomat and Trait ReligionAssigned < 1 and Trait BeingItalic < 1 and CultureType roman` |
| agent created | +1 | 100% | `AgentType = assassin and Trait ReligionAssigned < 1 and Trait BeingItalic < 1 and CultureType roman` |
| agent created | +1 | 100% | `AgentType = spy and Trait ReligionAssigned < 1 and Trait BeingItalic < 1 and CultureType roman` |
| on coming of age | +1 | 100% | `FatherTrait BeingItalic > 0` |
| when offered for adoption | +1 | 100% | `CultureType roman and not FactionType slave` |
| lesser general offered for adoption | +1 | 100% | `CultureType roman and not FactionType slave` |
| when offered for marriage | +1 | 100% | `CultureType roman and not FactionType slave` |
| accept bribe | +1 | 100% | `CultureType roman and not FactionType slave and Trait ReligionAssigned < 1` |
| on coming of age | +1 | 100% | `CultureType roman and not FactionType slave` |
| at the start of the character's turn | +1 | 100% | `CultureType roman and not FactionType slave and Trait ReligionAssigned < 1` |
| on coming of age | +1 | 100% | `CultureType roman and not FactionType slave and FatherTrait BeingIberian > 0` |

</details>

---

### Roman Sympathizer

Appears on family members — generals, governors, leaders · at most **2** characters may hold it · never on 18 of the cultures.

**Effects:** -2 Combat vs Rome, -2 Combat vs Roman Rebels, -2 Combat vs Roman Rebels, -1 Influence

> This man sees the future belongs to Rome, not with the twelve cities of the Etruscan League. He believes that in order to survive, the Etruscans should submit and willingly mix with the Romans, though not many share his views...

<details>
<summary>Cultures that never receive it (18)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 3 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 2% | `Trait Coward > 0 and Trait Roman_Sympathizer = 0 and Trait Wealthy > 0 and Trait HatesRoman < 1 and Trait LoyaltyLevel < 5 and FactionType volsinii and I_SettlementOwner Arretium = romans_julii` |
| ending a turn in a settlement | +1 | 2% | `Trait FearsRoman > 0 and Trait Roman_Sympathizer = 0 and Trait Wealthy > 0 and Trait LoyaltyLevel < 5 and FactionType volsinii and I_SettlementOwner Arretium = romans_julii` |
| ending a turn in a settlement | +1 | 2% | `Trait Roman_Sympathizer = 0 and Trait LoyaltyLevel < 5 and FactionType volsinii and I_SettlementOwner Arretium = romans_julii` |

</details>

---

### Roman Sympathizer (Roman Sympathizer Oscan)

Appears on family members — generals, governors, leaders · at most **3** characters may hold it · never on 18 of the cultures.

**Effects:** -2 Combat vs Rome, -2 Combat vs Roman Rebels, -2 Combat vs Roman Rebels, -1 Influence

> This man believes that the Latin wolf will devour all Italia, and in order to survive, the Oscans must willingly submit and mix with the Romans. Few share his vision and most see him as a man who would sell his own people's for the promise of Roman citizenship.

<details>
<summary>Cultures that never receive it (18)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 4 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 2% | `Trait Coward > 0 and Trait Roman_Sympathizer_Oscan = 0 and Trait Wealthy > 0 and Trait HatesRoman < 1 and Trait LoyaltyLevel < 5 and FactionType samnites and I_SettlementOwner Arretium = romans_julii` |
| ending a turn in a settlement | +1 | 2% | `Trait Coward > 0 and Trait Roman_Sympathizer_Oscan = 0 and Trait Wealthy > 0 and Trait HatesRoman < 1 and Trait LoyaltyLevel < 5 and FactionType lucanians and I_SettlementOwner Arretium = romans_julii` |
| ending a turn in a settlement | +1 | 2% | `Trait Coward > 0 and Trait Roman_Sympathizer_Oscan = 0 and Trait Wealthy > 0 and Trait HatesRoman < 1 and Trait LoyaltyLevel < 5 and FactionType bruttians and I_SettlementOwner Arretium = romans_julii` |
| ending a turn in a settlement | +1 | 2% | `Trait Coward > 0 and Trait Roman_Sympathizer_Oscan = 0 and Trait Wealthy > 0 and Trait HatesRoman < 1 and Trait Capuan_Ambition < 1 and Trait LoyaltyLevel < 5 and FactionType capua and I_SettlementOwner Arretium = romans…` |

</details>

---

### Rootless

Appears on every character, agents included · pulls against [Partially Integrated](/Tarnholm/ris-wiki/wiki/traits-p#partially-integrated), Fully Integrated, [Roman Culture](/Tarnholm/ris-wiki/wiki/traits-r#roman-culture), Greek Culture, [Egyptian Culture](/Tarnholm/ris-wiki/wiki/traits-e#egyptian-culture), [Anatolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#anatolian-culture), [Mesopotamian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mesopotamian-culture), [Germanic Culture](/Tarnholm/ris-wiki/wiki/traits-g#germanic-culture), [Celtic Culture](/Tarnholm/ris-wiki/wiki/traits-c#celtic-culture), [Iberian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iberian-culture), [Scythian Culture](/Tarnholm/ris-wiki/wiki/traits-s#scythian-culture), [Thracian Culture](/Tarnholm/ris-wiki/wiki/traits-t#thracian-culture), [Phoenician Culture](/Tarnholm/ris-wiki/wiki/traits-p#phoenician-culture), [Libyan Culture](/Tarnholm/ris-wiki/wiki/traits-l#libyan-culture), [Indian](/Tarnholm/ris-wiki/wiki/traits-i#indian), [Iranian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iranian-culture), [Armenian Roots](/Tarnholm/ris-wiki/wiki/traits-a#armenian-roots), [Arab Roots](/Tarnholm/ris-wiki/wiki/traits-a#arab-roots), [Judaean Roots](/Tarnholm/ris-wiki/wiki/traits-j#judaean-roots), [Ethiopian Roots](/Tarnholm/ris-wiki/wiki/traits-e#ethiopian-roots), [Baltic Roots](/Tarnholm/ris-wiki/wiki/traits-b#baltic-roots), [Assyrian Roots](/Tarnholm/ris-wiki/wiki/traits-a#assyrian-roots), [Caucasian Roots](/Tarnholm/ris-wiki/wiki/traits-c#caucasian-roots), [Mysian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mysian-culture), [Lydian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lydian-culture), [Carian Culture](/Tarnholm/ris-wiki/wiki/traits-c#carian-culture), [Lycian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycian-culture), [Pamphylian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pamphylian-culture), [Pisidian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pisidian-culture), [Phrygian Culture](/Tarnholm/ris-wiki/wiki/traits-p#phrygian-culture), [Paphlagonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paphlagonian-culture), [Lycaonian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycaonian-culture), [Isaurian Culture](/Tarnholm/ris-wiki/wiki/traits-i#isaurian-culture), [Cilician](/Tarnholm/ris-wiki/wiki/traits-c#cilician), [Cappadocian Culture](/Tarnholm/ris-wiki/wiki/traits-c#cappadocian-culture), [Bithynian Culture](/Tarnholm/ris-wiki/wiki/traits-b#bithynian-culture), [Paeonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paeonian-culture), [Triballian Culture](/Tarnholm/ris-wiki/wiki/traits-t#triballian-culture), [Venetic Roots](/Tarnholm/ris-wiki/wiki/traits-v#venetic-roots), [Dardanian Roots](/Tarnholm/ris-wiki/wiki/traits-d#dardanian-roots), [Liburnian Roots](/Tarnholm/ris-wiki/wiki/traits-l#liburnian-roots), [Epirote Culture](/Tarnholm/ris-wiki/wiki/traits-e#epirote-culture), [Dorian Culture](/Tarnholm/ris-wiki/wiki/traits-d#dorian-culture), [Ionian Culture](/Tarnholm/ris-wiki/wiki/traits-i#ionian-culture), [Arcadian Culture](/Tarnholm/ris-wiki/wiki/traits-a#arcadian-culture), [Aeolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#aeolian-culture), [Northwest Greek Culture](/Tarnholm/ris-wiki/wiki/traits-n#northwest-greek-culture), [Greco-Bactrian Culture](/Tarnholm/ris-wiki/wiki/traits-g#greco-bactrian-culture), [Indo-Greek Culture](/Tarnholm/ris-wiki/wiki/traits-i#indo-greek-culture), [Makedonian Culture](/Tarnholm/ris-wiki/wiki/traits-m#makedonian-culture), [Illyrian Culture](/Tarnholm/ris-wiki/wiki/traits-i#illyrian-culture), [Delmato-Pannonian Roots](/Tarnholm/ris-wiki/wiki/traits-d#delmato-pannonian-roots).

**Effects:** -1 Influence, -5 Bribe Resistance · grants the epithet _the Mercenary_

> Having abandoned his people, this man is now part of our empire. Still, he has no family, tribe, or city to support and guarantee his status and rights. This puts him into a hard, doomed life in this lineage-based society.

<details>
<summary>How it is gained — 4 triggers, accept bribe</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| accept bribe | +2 | 100% | `not CultureType barbarian and not CultureType brittonic and not CultureType celtiberian and not Trait BeingGreek > 0` |
| accept bribe | +2 | 100% | `CultureType barbarian and Trait BeingCeltic < 1` |
| accept bribe | +2 | 100% | `CultureType brittonic and Trait BeingCeltic < 1` |
| accept bribe | +2 | 100% | `CultureType celtiberian and Trait BeingCeltic < 1` |

</details>

---

### Ruler of the Athenian League

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence, +1 Command

> The Athenian League has been reborn, what was once a defensive alliance, is now the arm of the Athenian hegemony in the region with our fleet navigating freely from Byzantium to Rhodes. This man sees himself not as a tyrant, but as a liberator of the Hellenes, strong enough to defy the Makedonians and other powers that dare threaten Athens and its allies.

<details>
<summary>How it is gained — 2 triggers, at the start of the character's turn, on becoming faction leader</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | +2 | 100% | `FactionType athens and Trait Overseer_Delian < 1 and IsFactionLeader and I_SettlementOwner Delos = athens and I_SettlementOwner Kos = athens and I_SettlementOwner Mytilene = athens and I_SettlementOwner Rhodes = athens a…` |
| on becoming faction leader | +1 | 100% | `FactionType athens and Trait Overseer_Delian < 1 and I_SettlementOwner Delos = athens and I_SettlementOwner Kos = athens and I_SettlementOwner Mytilene = athens and I_SettlementOwner Rhodes = athens and I_SettlementOwner…` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
