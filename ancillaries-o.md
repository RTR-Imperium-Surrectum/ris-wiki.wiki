# Retinue — O

[← all retinue](/Tarnholm/ris-wiki/wiki/ancillaries) · [all traits](/Tarnholm/ris-wiki/wiki/traits) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

**13** retinue members whose name begins with **O**.
[A](/Tarnholm/ris-wiki/wiki/ancillaries-a) · [B](/Tarnholm/ris-wiki/wiki/ancillaries-b) · [C](/Tarnholm/ris-wiki/wiki/ancillaries-c) · [D](/Tarnholm/ris-wiki/wiki/ancillaries-d) · [E](/Tarnholm/ris-wiki/wiki/ancillaries-e) · [F](/Tarnholm/ris-wiki/wiki/ancillaries-f) · [G](/Tarnholm/ris-wiki/wiki/ancillaries-g) · [H](/Tarnholm/ris-wiki/wiki/ancillaries-h) · [I](/Tarnholm/ris-wiki/wiki/ancillaries-i) · [J](/Tarnholm/ris-wiki/wiki/ancillaries-j) · [K](/Tarnholm/ris-wiki/wiki/ancillaries-k) · [L](/Tarnholm/ris-wiki/wiki/ancillaries-l) · [M](/Tarnholm/ris-wiki/wiki/ancillaries-m) · [N](/Tarnholm/ris-wiki/wiki/ancillaries-n) · **O** · [P](/Tarnholm/ris-wiki/wiki/ancillaries-p) · [Q](/Tarnholm/ris-wiki/wiki/ancillaries-q) · [R](/Tarnholm/ris-wiki/wiki/ancillaries-r) · [S](/Tarnholm/ris-wiki/wiki/ancillaries-s) · [T](/Tarnholm/ris-wiki/wiki/ancillaries-t) · [U](/Tarnholm/ris-wiki/wiki/ancillaries-u) · [V](/Tarnholm/ris-wiki/wiki/ancillaries-v) · [W](/Tarnholm/ris-wiki/wiki/ancillaries-w) · [X](/Tarnholm/ris-wiki/wiki/ancillaries-x) · [Y](/Tarnholm/ris-wiki/wiki/ancillaries-y) · [Z](/Tarnholm/ris-wiki/wiki/ancillaries-z)

### Obligation Slave

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/slave_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Enslaved Noble](/Tarnholm/ris-wiki/wiki/ancillaries-e#enslaved-noble), [Grudge Holding Slave](/Tarnholm/ris-wiki/wiki/ancillaries-g#grudge-holding-slave), [Sex Slave](/Tarnholm/ris-wiki/wiki/ancillaries-s#sex-slave) · never for 1 of the cultures.

**Effects:** +1 Influence

> Some people give up their freedom for their own survival, a tragic way indeed. But most of these people usually choose their lord well.

Acquisition is tied to the trait: [Benevolent Ruler](/Tarnholm/ris-wiki/wiki/traits-b#benevolent-ruler).

<details>
<summary>Cultures that never receive it (1)</summary>

[Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 2% | `AgentType = family and RemainingMPPercentage > 90 and not FactionType antigonid and not FactionType greeks and not FactionType sparta and not FactionType pergamon and not FactionType seleucid and Trait KindRuler > 0` |

</details>

---

### Observer of the Romans

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/older_man_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Observer of the Romans](/Tarnholm/ris-wiki/wiki/ancillaries-o#observer-of-the-romans-observer-romansb), [Observer of the Romans](/Tarnholm/ris-wiki/wiki/ancillaries-o#observer-of-the-romans-observer-romans).

**Effects:** +1 Combat vs Roman, +1 Line of Sight

> Rome is the biggest threat to world's balance of power even without a new Alexander. Those who witness how they fight and what they think know this best.

<details>
<summary>How it is gained — 4 triggers, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 1% | `IsGeneral and not FactionwideAncillaryExists Observer_on_Romans and WorldwideAncillaryExists marius and I_NumberOfSettlements romans_julii > 80 and not FactionType romans_julii and not FactionType roman_rebels_1 and not …` |
| at the end of the character's turn | 1% | `IsGeneral and not FactionwideAncillaryExists Observer_on_Romans and I_NumberOfSettlements romans_julii > 45 and not FactionType romans_julii and not FactionType roman_rebels_1 and not FactionType roman_rebels_2` |
| at the end of the character's turn | 1% | `IsGeneral and not FactionwideAncillaryExists Observer_on_Romans and I_NumberOfSettlements roman_rebels_1 > 45 and not FactionType romans_julii and not FactionType roman_rebels_1 and not FactionType roman_rebels_2` |
| at the end of the character's turn | 1% | `IsGeneral and not FactionwideAncillaryExists Observer_on_Romans and I_NumberOfSettlements roman_rebels_2 > 45 and not FactionType romans_julii and not FactionType roman_rebels_1 and not FactionType roman_rebels_2` |

</details>

---

### Observer of the Romans (Observer Romans)

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/older_man_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Observer of the Romans](/Tarnholm/ris-wiki/wiki/ancillaries-o#observer-of-the-romans-observer-romansb), [Observer of the Romans](/Tarnholm/ris-wiki/wiki/ancillaries-o#observer-of-the-romans).

**Effects:** +1 Combat vs Roman, +1 Line of Sight

> Rome is the biggest threat to world's balance of power even without a new Alexander. Those who witness how they fight and what they think know this best.

<details>
<summary>How it is gained — 3 triggers, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 1% | `IsGeneral and not FactionwideAncillaryExists Observer_Romans and I_NumberOfSettlements romans_julii > 45 and not FactionType romans_julii and not FactionType roman_rebels_1 and not FactionType roman_rebels_2` |
| at the end of the character's turn | 1% | `IsGeneral and not FactionwideAncillaryExists Observer_Romans and I_NumberOfSettlements roman_rebels_1 > 45 and not FactionType romans_julii and not FactionType roman_rebels_1 and not FactionType roman_rebels_2` |
| at the end of the character's turn | 1% | `IsGeneral and not FactionwideAncillaryExists Observer_Romans and I_NumberOfSettlements roman_rebels_2 > 45 and not FactionType romans_julii and not FactionType roman_rebels_1 and not FactionType roman_rebels_2` |

</details>

---

### Observer of the Romans (Observer RomansB)

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/older_man_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Observer of the Romans](/Tarnholm/ris-wiki/wiki/ancillaries-o#observer-of-the-romans-observer-romans), [Observer of the Romans](/Tarnholm/ris-wiki/wiki/ancillaries-o#observer-of-the-romans).

**Effects:** +1 Combat vs Roman, +1 Line of Sight

> Rome is the biggest threat to world's balance of power even without a new Alexander. Those who witness how they fight and what they think know this best.

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 1% | `IsGeneral and not FactionwideAncillaryExists Observer_RomansB and I_NumberOfSettlements romans_julii > 45 and not FactionType romans_julii and not FactionType roman_rebels_1 and not FactionType roman_rebels_2` |

</details>

---

### Oikonomos

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/office_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Bibliophylax](/Tarnholm/ris-wiki/wiki/ancillaries-b#bibliophylax), [Chaldean](/Tarnholm/ris-wiki/wiki/ancillaries-c#chaldean), [Dioiketes](/Tarnholm/ris-wiki/wiki/ancillaries-d#dioiketes) · never for 14 of the cultures.

**Effects:** +1 Management, +1 Influence, +10 Trading

> Oikonomos is a financial official who oversees royal possessions, and manages local taxes and other economic matters in the Hellenistic kingdoms.

<details>
<summary>Cultures that never receive it (14)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

_No trigger in the file grants this — it comes from the campaign script or an event, and is listed here because the game still shows it when it arrives._

---

### Old Battle Companion

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/barbarian_beardy_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Drinking Companion](/Tarnholm/ris-wiki/wiki/ancillaries-d#drinking-companion), [Long Separated Friend](/Tarnholm/ris-wiki/wiki/ancillaries-l#long-separated-friend), [Trusted Drinking Companion](/Tarnholm/ris-wiki/wiki/ancillaries-t#trusted-drinking-companion) · never for 13 of the cultures.

**Effects:** +1 Influence, +1 Personal Security, +1 Bodyguard Valour

> Life is short, especially for brave men. Those who have survived, live and celebrate the memories of their lost companions. Every cup of wine we drink together is for our fallen comrades.

Acquisition is tied to traits: [Proudly Scarred](/Tarnholm/ris-wiki/wiki/traits-p#proudly-scarred), [Green](/Tarnholm/ris-wiki/wiki/traits-g#green).

<details>
<summary>Cultures that never receive it (13)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 2% | `Trait GeneralExperience >= 4 and SettlementBuildingExists >= tavern and IsGeneral and Attribute Command >= 4 and Trait BattleScarred >= 1` |

</details>

---

### Old Seadog

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/barbarian_beardy_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Seamaster](/Tarnholm/ris-wiki/wiki/ancillaries-s#seamaster).

**Effects:** +1 Command, +3 Movement Points

> This sailor has been at sea so long that nothing ever surprises him anymore. Listen to him and you'll sail past any danger.

Acquisition is tied to the trait: [Junior Admiral](/Tarnholm/ris-wiki/wiki/traits-admirals#junior-admiral).

<details>
<summary>How it is gained — 3 triggers, new admiral created, after a battle</summary>

| When | Chance | Conditions |
|---|---:|---|
| new admiral created | 3% | `SettlementBuildingExists >= shipwright` |
| after a battle | 3% | `AgentType = admiral and WonBattle and Trait AdmiralExperience > 2` |
| new admiral created | 1% | `SettlementBuildingExists >= awesome_temple` |

</details>

---

### Olive Grower

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/older_man_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">

**Effects:** +1 Farming

> This man knows the secret of making olives grow plump and plentiful. While your people praise his work, you just smile at the wealth it brings to your coffers.

Acquisition is tied to traits: [Grower](/Tarnholm/ris-wiki/wiki/traits-g#grower), [Likes Olives](/Tarnholm/ris-wiki/wiki/traits-l#likes-olives).

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait OliveLover >= 1 and RemainingMPPercentage > 90 and SettlementBuildingExists >= olive_1 and CultureType carthaginian` |
| ending a turn in a settlement | 1% | `Trait GoodFarmer >= 2 and RemainingMPPercentage > 90 and SettlementBuildingExists >= olive_1` |

</details>

---

### Oracle

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/mystic_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 6 of the cultures.

**Effects:** +1 Influence, +1 Management

> This oracle speaks in riddles, offering cryptic revelations that somehow turn out to be true... eventually.

Acquisition is tied to traits: [Reverent](/Tarnholm/ris-wiki/wiki/traits-r#reverent), [Favour of the Gods](/Tarnholm/ris-wiki/wiki/traits-f#favour-of-the-gods), [Rational Concerns](/Tarnholm/ris-wiki/wiki/traits-r#rational-concerns).

<details>
<summary>Cultures that never receive it (6)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian)

</details>

<details>
<summary>How it is gained — 7 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait Pious > 2 and HasResource greece` |
| ending a turn in a settlement | 1% | `Trait ReligiousMania > 1 and HasResource greece` |
| ending a turn in a settlement | 1% | `Trait Pious > 1 and SettlementName Delphoi` |
| ending a turn in a settlement | 1% | `Trait Pious > 1 and SettlementName Dodona` |
| ending a turn in a settlement | 2% | `Trait Superstitious >= 1 and RemainingMPPercentage > 90 and SettlementBuildingExists >= brewery` |
| ending a turn in a settlement | 2% | `IsGeneral and RemainingMPPercentage > 90 and Trait Superstitious >= 2` |
| ending a turn in a settlement | 2% | `Trait Superstitious >= 1 and RemainingMPPercentage > 90 and SettlementBuildingExists >= temple_unique_sp1` |

</details>

---

### Orator

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/equestrian.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 7 of the cultures.

**Effects:** +1 Influence, +1 Troop Morale

> Oratory can be defined as the skill of getting people to listen in spite of themselves. The message can be whatever the paymaster requires...

Acquisition is tied to traits: NaturalCharisma, [Political General](/Tarnholm/ris-wiki/wiki/traits-p#political-general), [Aspiring Politician](/Tarnholm/ris-wiki/wiki/traits-a#aspiring-politician).

<details>
<summary>Cultures that never receive it (7)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 5 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 3% | `IsGeneral and RemainingMPPercentage > 90 and SettlementBuildingExists >= odeon and SettlementBuildingExists >= imperial_palace` |
| ending a turn in a settlement | 3% | `Trait NaturalCharisma > 4 and RemainingMPPercentage > 90 and SettlementBuildingExists >= imperial_palace` |
| ending a turn in a settlement | 3% | `Trait Political_General > 0 and RemainingMPPercentage > 90 and SettlementBuildingExists >= imperial_palace` |
| ending a turn in a settlement | 3% | `Trait PoliticsSkill > 1 and RemainingMPPercentage > 90 and SettlementBuildingExists >= imperial_palace` |
| ending a turn in a settlement | 1% | `RemainingMPPercentage > 90 and SettlementBuildingExists = scriptorium_sp3 and RandomPercent < 10 and IsGeneral` |

</details>

---

### Over-Protective Nanny

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/older_woman_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 8 of the cultures.

**Effects:** -1 Influence, +1 Management

> "Nanny knows best…" This guardian gives you comfort and security, albeit with a touch of suffocating protection.

Acquisition is tied to the trait: [Scant Trust](/Tarnholm/ris-wiki/wiki/traits-s#scant-trust).

<details>
<summary>Cultures that never receive it (8)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 2 triggers, on coming of age, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| on coming of age | 7% | `FatherTrait Paranoia >= 2` |
| at the end of the character's turn | 1% | `EndedInSettlement and RemainingMPPercentage > 90 and SettlementBuildingExists >= mic_3 and RandomPercent < 10 and IsGeneral` |

</details>

---

### Overbearing Mother

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/mad_woman_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Terrible Poet](/Tarnholm/ris-wiki/wiki/ancillaries-t#terrible-poet), [Nosy Mother](/Tarnholm/ris-wiki/wiki/ancillaries-n#nosy-mother) · never for 15 of the cultures.

**Effects:** -1 Influence, +1 Management

> "Mother isn't quite... Herself... Today." In fact, Mother dearest has opinions on everything, and she insists on sharing them loudly and frequently

Acquisition is tied to the trait: [Strict](/Tarnholm/ris-wiki/wiki/traits-s#strict).

<details>
<summary>Cultures that never receive it (15)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 1 trigger, on coming of age</summary>

| When | Chance | Conditions |
|---|---:|---|
| on coming of age | 3% | `FatherTrait AuthoritarianRomanVirtue >= 1` |

</details>

---

### Overseer

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/muscular_man_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">

**Effects:** -1 Influence, +1 Farming

> Strong backs are useful in working the fields, but proper 'encouragement' from an overseer is also needed.

Acquisition is tied to traits: [Strict Governor](/Tarnholm/ris-wiki/wiki/traits-s#strict-governor), [Insensitive Ruler](/Tarnholm/ris-wiki/wiki/traits-i#insensitive-ruler).

<details>
<summary>How it is gained — 7 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 2% | `IsGeneral and RemainingMPPercentage > 90 and SettlementBuildingExists >= shifting_cultivation_fields and Trait HarshRuler >= 1` |
| ending a turn in a settlement | 2% | `Trait HarshRuler >= 1 and RemainingMPPercentage > 90 and SettlementBuildingExists >= irrigation_ditches` |
| ending a turn in a settlement | 2% | `Trait Authoritarian >= 1 and RemainingMPPercentage > 90 and SettlementBuildingExists >= irrigation_ditches` |
| ending a turn in a settlement | 2% | `Trait Authoritarian >= 1 and RemainingMPPercentage > 90 and SettlementBuildingExists >= contour_furrows` |
| ending a turn in a settlement | 2% | `Trait Authoritarian >= 1 and RemainingMPPercentage > 90 and SettlementBuildingExists >= drainage_canals` |
| ending a turn in a settlement | 2% | `Trait Authoritarian >= 1 and RemainingMPPercentage > 90 and SettlementBuildingExists >= land_clearance` |
| ending a turn in a settlement | 2% | `Trait HarshRuler >= 1 and RemainingMPPercentage > 90 and SettlementBuildingExists >= land_clearance` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
