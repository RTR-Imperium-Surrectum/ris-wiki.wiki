# Traits — E

[← all traits](/Tarnholm/ris-wiki/wiki/traits) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

**87** traits whose display name begins with **E**.
[A](/Tarnholm/ris-wiki/wiki/traits-a) · [B](/Tarnholm/ris-wiki/wiki/traits-b) · [C](/Tarnholm/ris-wiki/wiki/traits-c) · [D](/Tarnholm/ris-wiki/wiki/traits-d) · **E** · [F](/Tarnholm/ris-wiki/wiki/traits-f) · [G](/Tarnholm/ris-wiki/wiki/traits-g) · [H](/Tarnholm/ris-wiki/wiki/traits-h) · [I](/Tarnholm/ris-wiki/wiki/traits-i) · [J](/Tarnholm/ris-wiki/wiki/traits-j) · [K](/Tarnholm/ris-wiki/wiki/traits-k) · [L](/Tarnholm/ris-wiki/wiki/traits-l) · [M](/Tarnholm/ris-wiki/wiki/traits-m) · [N](/Tarnholm/ris-wiki/wiki/traits-n) · [O](/Tarnholm/ris-wiki/wiki/traits-o) · [P](/Tarnholm/ris-wiki/wiki/traits-p) · [Q](/Tarnholm/ris-wiki/wiki/traits-q) · [R](/Tarnholm/ris-wiki/wiki/traits-r) · [S](/Tarnholm/ris-wiki/wiki/traits-s) · [T](/Tarnholm/ris-wiki/wiki/traits-t) · [U](/Tarnholm/ris-wiki/wiki/traits-u) · [V](/Tarnholm/ris-wiki/wiki/traits-v) · [W](/Tarnholm/ris-wiki/wiki/traits-w) · [Y](/Tarnholm/ris-wiki/wiki/traits-y) · [Z](/Tarnholm/ris-wiki/wiki/traits-z)

### Eager for Action

Appears on family members — generals, governors, leaders · at most **3** characters may hold it.

**Effects:** +1 Troop Morale

> After a bit too much time spent resting in the camp and intertaining themselves with some promiscuous but quite beautiful local woman, the troops are now hungry for battle and the spoils it promises.

<details>
<summary>How it is gained — 3 triggers, character selected, ending a turn in a settlement, after a battle (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| character selected | +1 | 100% | `Trait Eager_For_Action > 0 and InEnemyLands and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 20% | `Trait ArmyCohesion < 3 and Trait Eager_For_Action < 1 and Trait AttunedGovernor < 1 and Trait CombatCasualties < 1 and Trait BadGeneral < 1 and Trait GeneralExperience > 2` |
| after a battle | loses1 | 100% | `Trait Eager_For_Action > 0` |

</details>

---

### Eagle Taker

Appears on family members — generals, governors, leaders · **3** levels.

| Level | At points | Effects |
|---|---:|---|
| **Eagle Taker** | 1 | +1 Command |
| **Two Eagles** | 2 | +2 Command |
| **Eagle Collector** · epithet _of the Eagles_ | 3 | +3 Command |

<details>
<summary>What the game says at each level</summary>

**Eagle Taker** — Taking a Roman Eagle standard in battle is a great achievement.

**Two Eagles** — Taking two Eagles in battle makes this man a true hero.

**Eagle Collector** — Taking more than two Eagles makes this man a Legend.


</details>

<details>
<summary>How it is gained — 1 trigger, captured legionary eagle</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| captured legionary eagle | +1 | 100% | always |

</details>

---

### Ecclesia

Appears on every character, agents included · never on 14 of the cultures.

**Effects:** +1 Influence

> This man is a member by right of the Spartan Assembly. Called the 'Ecclesia', the Spartiate Assembly consisted of men above 18yrs. They could only vote YES or NO (by making noise), and were subject to veto. They could only meet on summons and discuss what was submitted to them.

<details>
<summary>Cultures that never receive it (14)</summary>

[Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian)

</details>

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn, agent created</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 100% | `IsGeneral and FactionType sparta and not IsFactionLeader and not IsFactionHeir and Trait Spartiates = 1` |
| agent created | +1 | 100% | `AgentType = diplomat and FactionType sparta` |

</details>

---

### Ecclesia (Greek Government Ecclesia)

Appears on family members — generals, governors, leaders · never on 16 of the cultures.

**Effects:** no stat effects

> This man is a member of the Assembly as a citizen. Sometimes called the 'Ecclesia', the central events of the Athenian democracy were the meetings of the assembly. Unlike a parliament, the assembly's members were not elected, but attended by right when they chose. Greek democracy created at Athens was a direct, not a representative democracy: any adult male citizen of age could take part, and it was a duty to do so. The officials of the democracy were in part elected by the Assembly and in large part chosen by lot.\n\nThe assembly had four main functions; it made executive pronouncements (decrees, such as deciding to go to war or granting citizenship to a foreigner); it elected some officials; it legislated; and it tried political crimes. As the system evolved these last two functions were shifted to the law courts. The standard format was that of speakers making speeches for and against a position followed by a general vote (usually by show of hands) of yes or no. Though there might be blocs of opinion, sometimes enduring, on crucial issues, there were no political parties and likewise no government or opposition. Voting was by simple majority. In the 5th century at least there were scarcely any limits on the power exercised by the assembly. If the assembly broke the law, the only thing that might happen is that it would punish those who had made the proposal that it had agreed to. If a mistake had been made, from the assembly's viewpoint it could only be because it had been misled.\n\nAsemblies were present in most Greek cities and city-states, with various amounts of power. The Assembly of Macedon was dissolved after Macedon's defeat at the hands of the Romans.

<details>
<summary>Cultures that never receive it (16)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 100% | `FactionType athens and Trait City_Officials = 1 and Trait Wealthy > 1 and Trait NaturalCharisma > 2 and Trait Greek_Government_Ecclesia = 0 and SettlementBuildingExists = imperial_palace` |

</details>

---

### Edonian

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Edonian_

> This man is a member of the Edonians Tribe

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Educated in Alexandria

Appears on family members — generals, governors, leaders.

**Effects:** +1 Management

> This man was sent to Alexandria by his father during his youth to become an erudite person and to reinforce his relations with other powerful families. During his time in the city, he has had the opportunity to learn the Egyptian language together with the Philosophy and traditions of his own people.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 10% | `Trait NaturalIntelligence > 3 and Trait Ignorance < 1 and Trait AlexandriaEducation < 1 and Trait SyracuseEducation < 1 and Trait AthenianEducation < 1 and Trait Unschooled < 1 and SettlementName Alexandria and Trait Tur…` |

</details>

---

### Educated in Athens

Appears on family members — generals, governors, leaders.

**Effects:** +1 Management

> During his youth, this man was sent to Athens, by his father, to become an erudite person and reinforce his relations with other families. During his time in the city, he has had the opportunity to learn the Greek language together with the Philosophy, History and Mathematics.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 10% | `Trait NaturalIntelligence > 3 and Trait Ignorance < 1 and Trait AthenianEducation < 1 and Trait Unschooled < 1 and SettlementName Athens and Trait TurnsAlive < 3` |

</details>

---

### Educated in Carthage

Appears on family members — generals, governors, leaders · **2** levels.

| Level | At points | Effects |
|---|---:|---|
| **Educated in Carthage** | 3 | +5 Trading, +1 Management |
| **Highly Educated in Carthage** | 6 | +10 Trading, +1 Management |

<details>
<summary>What the game says at each level</summary>

**Educated in Carthage** — During his youth, this man was sent to Carthage, by his father, to become an erudite person and reinforce his relations with other allied Carthaginian families. During his time in the city, he has had the opportunity to learn the Greek language together with the Philosophy and traditions of his people.

**Highly Educated in Carthage** — During his youth, this man was sent to Carthage, by his father, to become an erudite person and reinforce his relations with other allied Carthaginian families. During his time in the city, he was highly educated in the Greek language together with the philosophy, history and merchant ways of his people.


</details>

Retinue whose arrival is tied to this trait: [Agricultural Expert](/Tarnholm/ris-wiki/wiki/ancillaries-a#agricultural-expert), [Astrologer](/Tarnholm/ris-wiki/wiki/ancillaries-a#astrologer), [Foreign Affairs Scholar](/Tarnholm/ris-wiki/wiki/ancillaries-f#foreign-affairs-scholar), [Grain Merchant](/Tarnholm/ris-wiki/wiki/ancillaries-g#grain-merchant), [Master of Assassins](/Tarnholm/ris-wiki/wiki/ancillaries-m#master-of-assassins), [Merchant](/Tarnholm/ris-wiki/wiki/ancillaries-m#merchant), [Numismatist](/Tarnholm/ris-wiki/wiki/ancillaries-n#numismatist), [Silver Merchant](/Tarnholm/ris-wiki/wiki/ancillaries-s#silver-merchant), [Strategist](/Tarnholm/ris-wiki/wiki/ancillaries-s#strategist), [Wise Mentor](/Tarnholm/ris-wiki/wiki/ancillaries-w#wise-mentor).

<details>
<summary>How it is gained — 3 triggers, on coming of age, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +3 | 20% | `CultureType carthaginian and Trait Ignorance < 1 and Trait Scholarly < 1 and Trait Unschooled < 1 and Trait NaturalIntelligence > 3` |
| ending a turn in a settlement | +1 | 10% | `Trait NaturalIntelligence > 3 and Trait Ignorance < 1 and Trait CarthageEducation < 2 and Trait SyracuseEducation < 1 and Trait Unschooled < 1 and SettlementName Carthage and Trait TurnsAlive < 3` |
| on coming of age | +3 | 20% | `FactionType carthage and FatherTrait Carthaginian_Aristocrat = 1` |

</details>

---

### Educated in Carthage (Numidian Education Cart)

Appears on family members — generals, governors, leaders.

**Effects:** +1 Management

> This man was sent to Carthage by his father during his youth in order to become an erudite person and to reinforce his familiar relations with other allied Carthaginian families. He has had the opportunity to learn the Punic language and even the Greek language together with the Philosophy and the Carthaginian traditions.

<details>
<summary>How it is gained — 3 triggers, on coming of age, when offered for adoption, when offered for marriage</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 20% | `Trait NaturalIntelligence > 2 and ( FactionType massylii or FactionType masaesyli )` |
| when offered for adoption | +1 | 20% | `Trait NaturalIntelligence > 2 and ( FactionType massylii or FactionType masaesyli )` |
| when offered for marriage | +1 | 20% | `Trait NaturalIntelligence > 2 and ( FactionType massylii or FactionType masaesyli )` |

</details>

---

### Educated in Syracuse

Appears on family members — generals, governors, leaders.

**Effects:** +30 Siege Engineering, +1 Management

> During his youth, this man was sent to Syracuse, by his father, to become an erudite person and reinforce his relations with other allied Syracusan families. In Syracuse, he has had the opportunity to learn not just how to defend a city but how to bring one to its knees. He also learned about Philosophy and traditions.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 10% | `Trait NaturalIntelligence > 3 and Trait Ignorance < 1 and Trait CarthageEducation < 1 and Trait SyracuseEducation < 1 and Trait AthenianEducation < 1 and Trait Unschooled < 1 and SettlementName Syracuse and Trait TurnsAl…` |

</details>

---

### Effect Removed

Appears on family members — generals, governors, leaders · pulls against [Weatherbound](/Tarnholm/ris-wiki/wiki/traits-w#weatherbound), [Bad Omen](/Tarnholm/ris-wiki/wiki/traits-b#bad-omen), [Unpaid Army](/Tarnholm/ris-wiki/wiki/traits-u#unpaid-army), [Affected by Desertion](/Tarnholm/ris-wiki/wiki/traits-a#affected-by-desertion), [Fake Omens](/Tarnholm/ris-wiki/wiki/traits-f#fake-omens), [Betrayal Attempt](/Tarnholm/ris-wiki/wiki/traits-b#betrayal-attempt), [Supplies Raided](/Tarnholm/ris-wiki/wiki/traits-s#supplies-raided), [Largely Affected by Desertion](/Tarnholm/ris-wiki/wiki/traits-l#largely-affected-by-desertion).

**Effects:** no stat effects

> DefMove On - This trait should not appear at all!!!

<details>
<summary>How it is gained — 7 triggers, at the end of the character's turn, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 100% | `IsGeneral and Trait Bad_Omens > 0` |
| at the end of the character's turn | +1 | 100% | `IsGeneral and Trait Desertion > 0` |
| at the end of the character's turn | +1 | 100% | `IsGeneral and Trait Desertion_Major > 0` |
| at the end of the character's turn | +1 | 100% | `IsGeneral and Trait SkirmishLoser > 0` |
| at the end of the character's turn | +1 | 25% | `Trait Fake_Omens > 0` |
| at the end of the character's turn | +1 | 100% | `IsGeneral and Trait Supplies_Raid > 0` |
| at the start of the character's turn | +1 | 100% | `IsGeneral and Trait Betrayal_Attempt > 0` |

</details>

---

### Effect Removed (Remove Injury)

Appears on family members — generals, governors, leaders · pulls against [Injured by Assassins](/Tarnholm/ris-wiki/wiki/traits-i#injured-by-assassins).

**Effects:** no stat effects

> DefMove On - This trait should not appear at all!!!

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 100% | `IsGeneral and Trait Injured > 0` |

</details>

---

### Effect Removed (Remove Thirst)

Appears on family members — generals, governors, leaders · pulls against [Feeling Thirsty](/Tarnholm/ris-wiki/wiki/traits-f#feeling-thirsty).

**Effects:** no stat effects

> DefMove On - This trait should not appear at all!!!

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 100% | `Trait Thirsty = 1 and Trait Supplies > 4` |
| at the end of the character's turn | +2 | 100% | `Trait Thirsty = 2 and Trait Supplies > 4` |

</details>

---

### Egyptian Culture

Appears on every character, agents included · **3** levels · pulls against [Roman Culture](/Tarnholm/ris-wiki/wiki/traits-r#roman-culture), Greek Culture, [Anatolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#anatolian-culture), [Mesopotamian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mesopotamian-culture), [Germanic Culture](/Tarnholm/ris-wiki/wiki/traits-g#germanic-culture), [Celtic Culture](/Tarnholm/ris-wiki/wiki/traits-c#celtic-culture), [Iberian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iberian-culture), [Scythian Culture](/Tarnholm/ris-wiki/wiki/traits-s#scythian-culture), [Thracian Culture](/Tarnholm/ris-wiki/wiki/traits-t#thracian-culture), [Illyrian Culture](/Tarnholm/ris-wiki/wiki/traits-i#illyrian-culture), [Phoenician Culture](/Tarnholm/ris-wiki/wiki/traits-p#phoenician-culture), [Libyan Culture](/Tarnholm/ris-wiki/wiki/traits-l#libyan-culture), [Indian](/Tarnholm/ris-wiki/wiki/traits-i#indian), [Iranian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iranian-culture), [Armenian Roots](/Tarnholm/ris-wiki/wiki/traits-a#armenian-roots), [Arab Roots](/Tarnholm/ris-wiki/wiki/traits-a#arab-roots), [Judaean Roots](/Tarnholm/ris-wiki/wiki/traits-j#judaean-roots), [Ethiopian Roots](/Tarnholm/ris-wiki/wiki/traits-e#ethiopian-roots), [Baltic Roots](/Tarnholm/ris-wiki/wiki/traits-b#baltic-roots), [Assyrian Roots](/Tarnholm/ris-wiki/wiki/traits-a#assyrian-roots), [Caucasian Roots](/Tarnholm/ris-wiki/wiki/traits-c#caucasian-roots), [Mysian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mysian-culture), [Lydian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lydian-culture), [Carian Culture](/Tarnholm/ris-wiki/wiki/traits-c#carian-culture), [Lycian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycian-culture), [Pamphylian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pamphylian-culture), [Pisidian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pisidian-culture), [Phrygian Culture](/Tarnholm/ris-wiki/wiki/traits-p#phrygian-culture), [Paphlagonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paphlagonian-culture), [Lycaonian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycaonian-culture), [Isaurian Culture](/Tarnholm/ris-wiki/wiki/traits-i#isaurian-culture), [Cilician](/Tarnholm/ris-wiki/wiki/traits-c#cilician), [Cappadocian Culture](/Tarnholm/ris-wiki/wiki/traits-c#cappadocian-culture), [Bithynian Culture](/Tarnholm/ris-wiki/wiki/traits-b#bithynian-culture), [Paeonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paeonian-culture), [Triballian Culture](/Tarnholm/ris-wiki/wiki/traits-t#triballian-culture), [Venetic Roots](/Tarnholm/ris-wiki/wiki/traits-v#venetic-roots), [Delmato-Pannonian Roots](/Tarnholm/ris-wiki/wiki/traits-d#delmato-pannonian-roots), [Dardanian Roots](/Tarnholm/ris-wiki/wiki/traits-d#dardanian-roots), [Liburnian Roots](/Tarnholm/ris-wiki/wiki/traits-l#liburnian-roots), [Cypriot Greek Culture](/Tarnholm/ris-wiki/wiki/traits-c#cypriot-greek-culture), [Epirote Culture](/Tarnholm/ris-wiki/wiki/traits-e#epirote-culture), [Makedonian Culture](/Tarnholm/ris-wiki/wiki/traits-m#makedonian-culture) · sons inherit it 1% of the time · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Egyptian Culture** | 1 | +1 [Egyptian](/Tarnholm/ris-wiki/wiki/religions-egyptian) belief |
| **True Egyptian** | 5 | +1 Management, +1 Farming, +1 [Egyptian](/Tarnholm/ris-wiki/wiki/religions-egyptian) belief |
| **Respected Egyptian** | 12 | +1 Management, -1 Unrest, +1 Farming, +10 Bribe Resistance, +1 [Egyptian](/Tarnholm/ris-wiki/wiki/religions-egyptian) belief |

<details>
<summary>What the game says at each level</summary>

**Egyptian Culture** — This man is a proud Son of Egypt. He knows his way around the Nile as well as the inside of a pyramid.

**True Egyptian** — This man is Egyptian. A true Egyptian, he’s equally at home discussing the mysteries of the afterlife or the latest irrigation techniques.

**Respected Egyptian** — This man is Egyptian. Revered by his people, he’s a master of both farming and sphinx-related facts.


</details>

Retinue whose arrival is tied to this trait: [Harkhebi](/Tarnholm/ris-wiki/wiki/ancillaries-h#harkhebi), [Manetho](/Tarnholm/ris-wiki/wiki/ancillaries-m#manetho).

<details>
<summary>How it is gained — 50 triggers, on coming of age, when offered for adoption, agent created, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FatherTrait BeingEgyptian > 0` |
| on coming of age | +2 | 17% | `FatherTrait BeingEgyptian > 0` |
| when offered for adoption | +1 | 5% | `FactionLeaderTrait BeingMacedonian > 0 and FactionType ptolemaic` |
| when offered for adoption | +1 | 92% | `FactionLeaderTrait BeingEgyptian > 0 and FactionType ptolemaic` |
| when offered for adoption | +2 | 17% | `FactionLeaderTrait BeingEgyptian > 0 and FactionType ptolemaic` |
| when offered for adoption | +1 | 45% | `FactionLeaderTrait BeingEthiopian > 0 and FactionType ptolemaic` |
| when offered for adoption | +1 | 45% | `FactionLeaderTrait BeingJudaean > 0 and FactionType ptolemaic` |
| agent created | +1 | 100% | `AgentType = diplomat and Trait ReligionAssigned < 1 and FactionType egypt` |
| agent created | +1 | 100% | `AgentType = assassin and Trait ReligionAssigned < 1 and FactionType egypt` |
| agent created | +1 | 100% | `AgentType = spy and Trait ReligionAssigned < 1 and FactionType egypt` |
| when offered for adoption | +1 | 100% | `FactionLeaderTrait BeingMacedonian < 1 and FactionLeaderTrait BeingEthiopian < 1 and FactionLeaderTrait BeingEgyptian < 1 and FactionLeaderTrait BeingJudaean < 1 and FactionType ptolemaic` |
| when offered for adoption | +2 | 17% | `FactionLeaderTrait BeingMacedonian < 1 and FactionLeaderTrait BeingEthiopian < 1 and FactionLeaderTrait BeingEgyptian < 1 and FactionLeaderTrait BeingJudaean < 1 and FactionType ptolemaic` |
| when offered for adoption | +1 | 100% | `FactionLeaderTrait BeingMacedonian < 1 and FactionLeaderTrait BeingEthiopian < 1 and FactionLeaderTrait BeingEgyptian < 1 and FactionLeaderTrait BeingJudaean < 1 and FactionType egypt` |
| when offered for adoption | +2 | 17% | `FactionLeaderTrait BeingMacedonian < 1 and FactionLeaderTrait BeingEthiopian < 1 and FactionLeaderTrait BeingEgyptian < 1 and FactionLeaderTrait BeingJudaean < 1 and FactionType egypt` |
| when offered for adoption | +1 | 100% | `FactionLeaderTrait BeingEgyptian > 0 and Trait BeingMacedonian < 1 and Trait BeingEgyptian < 1 and Trait BeingEthiopian < 1 and Trait BeingJudaean < 1 and FactionType ptolemaic` |
| lesser general offered for adoption | +1 | 5% | `FactionLeaderTrait BeingMacedonian > 0 and FactionType ptolemaic` |
| lesser general offered for adoption | +1 | 80% | `FactionLeaderTrait BeingEgyptian > 0 and FactionType ptolemaic` |
| lesser general offered for adoption | +2 | 17% | `FactionLeaderTrait BeingEgyptian > 0 and FactionType ptolemaic` |
| lesser general offered for adoption | +1 | 30% | `FactionLeaderTrait BeingEthiopian > 0 and FactionType ptolemaic` |
| lesser general offered for adoption | +1 | 30% | `FactionLeaderTrait BeingJudaean > 0 and FactionType ptolemaic` |
| lesser general offered for adoption | +1 | 100% | `FactionLeaderTrait BeingEgyptian > 0 and Trait BeingMacedonian < 1 and Trait BeingEgyptian < 1 and Trait BeingEthiopian < 1 and Trait BeingJudaean < 1 and FactionType ptolemaic` |
| when offered for marriage | +1 | 90% | `FactionLeaderTrait BeingEgyptian > 0 and FactionType ptolemaic` |
| when offered for marriage | +2 | 17% | `FactionLeaderTrait BeingEgyptian > 0 and FactionType ptolemaic` |
| when offered for marriage | +1 | 30% | `FactionLeaderTrait BeingEthiopian > 0 and FactionType ptolemaic` |
| when offered for marriage | +1 | 30% | `FactionLeaderTrait BeingJudaean > 0 and FactionType ptolemaic` |
| when offered for marriage | +1 | 100% | `FactionLeaderTrait BeingEgyptian > 0 and FactionType ptolemaic` |
| when offered for marriage | +1 | 100% | `FactionLeaderTrait BeingMacedonian < 1 and FactionLeaderTrait BeingEthiopian < 1 and FactionLeaderTrait BeingEgyptian < 1 and FactionLeaderTrait BeingJudaean < 1 and FactionType ptolemaic` |
| when offered for marriage | +2 | 17% | `FactionLeaderTrait BeingMacedonian < 1 and FactionLeaderTrait BeingEthiopian < 1 and FactionLeaderTrait BeingEgyptian < 1 and FactionLeaderTrait BeingJudaean < 1 and FactionType ptolemaic` |
| when offered for marriage | +1 | 100% | `FactionLeaderTrait BeingEgyptian > 0 and Trait BeingMacedonian < 1 and Trait BeingEgyptian < 1 and Trait BeingEthiopian < 1 and Trait BeingJudaean < 1 and FactionType ptolemaic` |
| accept bribe | +1 | 100% | `FactionType ptolemaic and Trait ReligionAssigned < 1` |
| leader ordered bribery | +2 | 25% | `FactionType egypt and Trait BeingEgyptian > 0` |
| refuse bribe | +3 | 50% | `FactionType egypt and Trait BeingEgyptian > 0` |
| after a battle | +1 | 10% | `IsGeneral and WonBattle and FactionType egypt and Trait BeingEgyptian > 0` |
| on capturing a settlement | +1 | 20% | `FactionType egypt and Trait BeingEgyptian > 0` |
| leader destroyed faction | +1 | 100% | `FactionType egypt and Trait BeingEgyptian > 0` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait Pious > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait MathematicsSkill > 7` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait PoeticSkill > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait ArchitectSkill > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait PhilosophySkill > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait GoodFarmer > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait GoodAdministrator > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait StrategicSkill > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait Prim > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait Superstitious > 1` |
| at the end of the character's turn | +2 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait PublicFaith > 1` |
| at the end of the character's turn | +2 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait GoodBuilder > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait Aesthetic > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait KindRuler > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEgyptian > 0 and Trait Generous > 1` |

</details>

---

### Elaiousan

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Elaious_

> This man is from Elaious on the Thracian Chersonesos, the olive city. Protesilaos was the first Greek to set foot on the lands of Ilion outside the city of Elaious and according to the will of the gods, he was also the first to die.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 9 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Elaious = seleucid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Elaious = seleucid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Elaious = seleucid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Elaious = ptolemaic and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Elaious = ptolemaic and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Elaious = ptolemaic and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Elaious = antigonid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Elaious = antigonid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Elaious = antigonid and RandomPercent < 3` |

</details>

---

### Elder

Appears on family members — generals, governors, leaders · **3** levels · pulls against [The People's Assembly](/Tarnholm/ris-wiki/wiki/traits-t#the-people-s-assembly) · at most **80** characters may hold it · cannot fall back below level 1 · never on 17 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Elder** | 4 | +1 Law |
| **Renowned Elder** | 20 | +2 Law |
| **Plutocrat** | 30 | +1 Influence, +2 Law |

<details>
<summary>What the game says at each level</summary>

**Elder** — This man belongs to the Carthaginian senate (Roshim), the aristocratic institution that is in charge of both domestic (legislation and regulation of finances) and foreign policy (receiving ambassadors, ordering the recruitment of armies and sending directions and orders to the generals in times of war).\nThe senate is presided over by the suffetes and composed of hundreds of elders, but the real core that controls the institution is the permanent internal Sacred Council, formed by thirty individuals with broad powers.

**Renowned Elder** — Thanks to the political support, money, power and influence gathered by this man and his allies, he is now one of the most important and influential Elders of the Carthaginian senate. By holding this political position, it will be easier for him to achieve military commands and governorship over the many Carthaginian cities and regions.

**Plutocrat** — This man is now seen as a member of the top political-economic class of Carthage. As a Plutocrat, he wields power that can change many aspects of the lower classes at will with his wealth and political connections, but people usually don't really know much about who the Plutocrats are, as they mainly wield power from the backstage.


</details>

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 2% | `FactionType carthage and Trait Carthaginian_Aristocrat = 1 and Trait PoliticalSupport >= 3 and Trait NoPoliticsSkill < 1 and Trait EstatesC > 1` |
| at the end of the character's turn | +1 | 2% | `FactionType carthage and Trait Carthaginian_Aristocrat = 1 and Trait PoliticalSupport >= 3 and Trait NoPoliticsSkill < 1 and Trait Duty > 1 and Trait Wealthy > 1` |

</details>

---

### Elder (TheElder)

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence · grants the epithet _the Elder_

> Age has granted this man the respect of his peers. He has seen more campaigns than most and earned his place as a senior figure. His words carry weight, even if his body has begun to slow down.

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Elean

Appears on family members — generals, governors, leaders · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _the Elean_

> This man is Elean.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Elephant Enthusiast

Appears on family members — generals, governors, leaders · **2** levels · at most **8** characters may hold it.

| Level | At points | Effects |
|---|---:|---|
| **Elephant Enthusiast** | 1 | +1 Elephant Command |
| **Elephants Expert** | 3 | +2 Elephant Command |

<details>
<summary>What the game says at each level</summary>

**Elephant Enthusiast** — This man believes that elephants can be the advantage necessary to win battles. If it was up to him, his army would have at least fifty of these magnificent beasts!

**Elephants Expert** — Not everyone can control elephants in battle, but this man has a true talent for understanding how these magnificent beasts can be used. Considered an expert in the usage of war elephants, he knows the risks associated with them but remains optimistic that, with proper training, their usage can provide a decisive advantage in battle.


</details>

Retinue whose arrival is tied to this trait: [Elephant Trainer](/Tarnholm/ris-wiki/wiki/ancillaries-e#elephant-trainer).

<details>
<summary>How it is gained — 3 triggers, at the end of the character's turn, ending a turn in a settlement, after a battle</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `FactionType carthage and Trait Elephant_Fan < 1 and Trait GeneralExperience > 1 and Trait NaturalIntelligence > 3 and Trait NaturalEnergy > 3 and Attribute Command > 2` |
| ending a turn in a settlement | +1 | 1% | `FactionType carthage and Trait Elephant_Fan < 2 and Trait GeneralExperience > 2 and Trait NaturalIntelligence > 3 and Trait NaturalEnergy > 3 and Trait GoodCavalryGeneral > 0 and HasResource elephants` |
| after a battle | +1 | 10% | `WasAttacker and IsGeneral and WonBattle and FactionType carthage and Trait Elephant_Fan < 2 and Trait GeneralExperience > 2 and Trait NaturalIntelligence > 3 and Trait NaturalEnergy > 3 and Attribute Command > 3` |

</details>

---

### Elephantarkhos

Appears on family members — generals, governors, leaders · pulls against [Strategos Autokrator](/Tarnholm/ris-wiki/wiki/traits-governorships#the-traits), [Archistrategos](/Tarnholm/ris-wiki/wiki/traits-a#archistrategos), [Faction Leader](/Tarnholm/ris-wiki/wiki/traits-f#faction-leader) · at most **1** character may hold it · never on 17 of the cultures.

**Effects:** +1 Elephant Command, +1 Influence

> This man has been bestowed the title of Elephantarkhos, the Commander of the Elephant Corps. Meant to be a military title of perhaps the most prestigious arm of the royal army, it has become much more handy at court where it has greater uses for oneself...

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 2% | `IsGeneral and FactionType seleucid and Trait GeneralExperience >= 2 and Trait Strategos_Autokrator = 0 and Trait Archistrategos = 0 and Trait Elephantarkhos = 0 and Attribute Influence >= 3 and not IsFactionLeader` |

</details>

---

### Eleusinian Mysteries

Appears on family members — generals, governors, leaders · at most **8** characters may hold it.

**Effects:** +1 Influence

> This man has been initiated into the most holy and oldest of all mysteries in the Hellenic world, the Eleusinian Mysteries. Each year thousands of new initiates take part in the sacred rites held at Eleusis in honor of Demeter and Persephone. Initiated willingly, this ceremony involves rituals of purification, fasting, and the symbolic journey into the underworld, promising a better afterlife.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `IsGeneral and SettlementName Athens and not IsUnderSiege and Trait Pious > 1 and Trait Oracle_Blessed < 1 and Trait PublicAtheism < 1 and Trait Pragmatic < 1 and Trait Sacrilegious < 1 and RandomPercent < 10` |

</details>

---

### Eligible Age for Questorship

Appears on family members — generals, governors, leaders · **4** levels · cannot fall back below level 5.

| Level | At points | Effects |
|---|---:|---|
| **Eligible Age for Questorship** | 1 | no stat effects |
| **Eligible Age for Aedile** | 2 | no stat effects |
| **Eligible Age for Praetor** | 3 | no stat effects |
| **Eligible Age for Consulship** | 4 | no stat effects |

<details>
<summary>What the game says at each level</summary>

**Eligible Age for Questorship** — This man has now reached the required age to start his political career as a candidate for the office of questor, the lowest senatorial magistracy and required first step on the path to other, more powerful magistracies.

**Eligible Age for Aedile** — This man is now old enough to qualify for the office of Aedile.

**Eligible Age for Praetor** — This man is now old enough to qualify for the office of Praetor.

**Eligible Age for Consulship** — This man is now old enough to qualify for the office of Consul.


</details>

<details>
<summary>How it is gained — 4 triggers, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | +1 | 100% | `AgentType = family and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 ) and Trait SenatorAges < 1 and ( character_age = 30 or character_age = 31 or character_age = 32 or character_…` |
| at the start of the character's turn | +1 | 100% | `AgentType = family and CultureType roman and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 ) and Trait SenatorAges < 2 and ( character_age = 36 or character_age = 37 or character_…` |
| at the start of the character's turn | +1 | 100% | `AgentType = family and Trait SenatorAges < 3 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 ) and ( character_age = 39 or character_age = 40 or character_age = 41 )` |
| at the start of the character's turn | +1 | 100% | `AgentType = family and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 ) and Trait SenatorAges < 4 and Trait TurnsAlive > 3` |

</details>

---

### Eligible For Feasting

Appears on family members — generals, governors, leaders · **5** levels · never on 13 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Eligible For Feasting** | 1 | no stat effects |
| **Third Circle** | 5 | -2 Personal Security |
| **Second Circle** | 15 | +1 Influence |
| **Premier Circle** | 30 | +2 Personal Security, +1 Influence, +1 Command, +1 Law |
| **Feast Organizer** | 60 | +2 Influence, +2 Law, +5 Tax Collection, +4 Personal Security |

<details>
<summary>What the game says at each level</summary>

**Eligible For Feasting** — Having finally proven himself worthy, this man has completed the sacred rites and is now eligible to sit among his kinsmen in the grand feast. Feasts, after all, are where the real politics happen, with individuals and groups negotiating relationships, pursuing economic or political goals and competing for power, all over roast meat and mead! \nThe hierarchy is strict, with four levels, or circles: the third circle (lowest), the second circle (free warriors), the premier circle (aristocrats or retainers of a chief), and the feast organizers themselves (chiefs or other highly influential aristocrats).

**Third Circle** — This man has earned the right to sit within the lowest circle of the feast. Though his portion of roast meat may be meagre, and the measure of drink is hardly enough to quaff, he has nevertheless earned the right to sit within the circles of power. With a bit of luck and skill, he might rise beyond the shadows of the Third Circle. In time his reputation and renown may grow, and with it his portions!

**Second Circle** — This man belongs to the second circle within the feasting hierarchy. Here the hearth fire burns brighter, lighting the path this man seeks to walk. Like the drink which fills this man's horn, the aroma of ever greater influence is heady. Respected though he may be, his thirst for higher standing is not yet sated, and so this man looks to the hearth with a burning ambition, knowing that true power lies beyond his current seat.

**Premier Circle** — Few men are deemed worthy to sit in the premier circle of the feast, where the meat is tender and the wine flows freely, but this man is one of them. His is a place reserved only for those of the bluest blood, or the most trusted of blades. By their leader they sit, prime slices of meat and horns awash with drink before them. It is they who have the ear of their leader, it is their word which carries greater weight than the gold of lesser men.

**Feast Organizer** — This man does not partake of the feast, he commands it. Like the hearth which burns bright beneath his gaze, his is an ambition which could not be doused. The flames cast shadows upon the walls of the hall, but it is in his shadow that all men must walk. Whether it be pork, beef, beer or wine upon which his kinsmen sup, all know that the stores it comes from are the stores of this man, and it is by his decree that they have gathered to share in the fruits of the land.


</details>

<details>
<summary>Cultures that never receive it (13)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

Retinue whose arrival is tied to this trait: [Fable Weaver](/Tarnholm/ris-wiki/wiki/ancillaries-f#fable-weaver), [Lore Keeper](/Tarnholm/ris-wiki/wiki/ancillaries-l#lore-keeper), [Vates](/Tarnholm/ris-wiki/wiki/ancillaries-v#vates).

<details>
<summary>How it is gained — 28 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption, at the end of the character's turn (2 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +15 | 100% | `Trait CelticFeast < 1 and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic )` |
| when offered for adoption | +15 | 100% | `Trait CelticFeast < 1 and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic )` |
| lesser general offered for adoption | +15 | 100% | `Trait CelticFeast < 1 and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic )` |
| at the end of the character's turn | +1 | 100% | `Trait CelticFeast < 1 and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic ) and Trait TurnsAlive > 1` |
| ending a turn in a settlement | +30 | 100% | `Trait Temperament > 2 and RemainingMPPercentage > 85 and IsFactionLeader and Trait CelticFeast < 4 and Trait Unknown < 1 and Trait Reclusive < 1 and Trait NaturalCharisma > 2 and ( CultureType barbarian or CultureType da…` |
| ending a turn in a settlement | +5 | 20% | `Trait NaturalCharisma > 2 and RemainingMPPercentage > 85 and Trait TurnsAlive < 5 and IsFactionHeir and Trait CelticFeast < 5 and Trait Reclusive < 1 and ( CultureType barbarian or CultureType dacian or CultureType britt…` |
| ending a turn in a settlement | +5 | 20% | `IsFactionHeir and RemainingMPPercentage > 85 and Trait TurnsAlive < 5 and Trait CelticFeast < 5 and Trait Unknown < 1 and Trait Reclusive < 1 and ( CultureType barbarian or CultureType dacian or CultureType brittonic or …` |
| ending a turn in a settlement | +2 | 20% | `Trait CelticFeast = 1 and RemainingMPPercentage > 85 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and Attribute Influence < 4 and Trait Followers < 4` |
| ending a turn in a settlement | +2 | 20% | `Trait CelticFeast = 1 and RemainingMPPercentage > 85 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and Attribute Influence < 4 and Trait Reclusive > 0` |
| ending a turn in a settlement | +4 | 20% | `Trait CelticFeast = 1 and RemainingMPPercentage > 85 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and Attribute Influence < 4 and Trait NaturalCharisma < 3` |
| at the end of the character's turn | +4 | 20% | `Trait CelticFeast = 1 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and not CharacterIsLocal and Attribute Influence < 4 and Trait NaturalCharisma < 3` |
| ending a turn in a settlement | +14 | 5% | `Trait Selflessness > 2 and RemainingMPPercentage > 85 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and Attribute Influence > 3 and Trait CelticFeast = 1 and Trait NaturalCharisma > 2` |
| at the end of the character's turn | +4 | 100% | `Trait CelticFeast = 1 and Trait TurnsAlive > 4 and not IsFactionLeader and I_TurnNumber >=  6` |
| ending a turn in a settlement | +14 | 15% | `Trait CelticFeast = 1 and RemainingMPPercentage > 85 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and Attribute Influence < 5 and Trait GeneralExperience > 2` |
| ending a turn in a settlement | +29 | 20% | `Trait CelticFeast = 1 and RemainingMPPercentage > 85 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and Trait GeneralExperience > 2 and Trait NaturalCharisma > 2 and Trait Selflessness > 2` |
| ending a turn in a settlement | +4 | 30% | `Trait CelticFeast = 1 and RemainingMPPercentage > 85 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and Trait GeneralExperience > 2 and Trait Selflessness < 3 and Trait NaturalCharisma < 3` |
| ending a turn in a settlement | +29 | 15% | `Trait GeneralExperience > 2 and RemainingMPPercentage > 85 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and Attribute Influence > 4 and Trait CelticFeast = 1 and Trait NaturalCharisma > 2` |
| ending a turn in a settlement | +29 | 30% | `Trait GeneralExperience > 2 and RemainingMPPercentage > 85 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and Attribute Influence > 4 and Trait Brave > 1 and Trait CelticFeast = 1` |
| ending a turn in a settlement | +14 | 10% | `Trait GeneralExperience > 1 and RemainingMPPercentage > 85 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and Attribute Influence < 4 and Trait Selflessness < 3 and Trait NaturalCharisma < 3 and Trait CelticFeast = 1` |
| ending a turn in a settlement | +59 | 25% | `Trait GeneralExperience > 3 and RemainingMPPercentage > 85 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and Attribute Influence > 4 and Trait CelticFeast = 1 and Trait NaturalCharisma > 2` |
| ending a turn in a settlement | +1 | 75% | `Trait CelticFeast = 2 and RemainingMPPercentage > 85 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and Attribute Influence > 3 and Trait GeneralExperience > 2` |
| ending a turn in a settlement | +1 | 80% | `Trait GeneralExperience > 2 and RemainingMPPercentage > 85 and Trait TurnsAlive > 1 and Trait TurnsAlive < 5 and Attribute Influence > 4 and Trait NaturalCharisma > 2 and Trait Temperament > 2 and Trait CelticFeast = 3` |
| ending a turn in a settlement | +2 | 80% | `Trait GeneralExperience > 4 and RemainingMPPercentage > 85 and Trait TurnsAlive < 5 and Attribute Influence > 5 and Trait CelticFeast = 3` |
| ending a turn in a settlement | +3 | 80% | `Trait GeneralExperience > 4 and RemainingMPPercentage > 85 and Trait TurnsAlive < 5 and Attribute Influence > 6 and Trait NaturalCharisma > 2 and Trait Temperament > 2 and Trait CelticFeast = 4` |
| ending a turn in a settlement | +3 | 80% | `Trait CelticFeast = 4 and RemainingMPPercentage > 85 and Trait TurnsAlive < 5 and Attribute Influence > 7 and Trait Temperament > 2 and Trait NaturalCharisma > 2` |
| ending a turn in a settlement | +1 | 20% | `Trait Wealthy_Barbarian > 1 and Trait CelticFeast < 4 and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic )` |
| ending a turn in a settlement | loses15 | 25% | `Trait Indebted_Barbarian > 0 and Trait CelticFeast = 4 and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic )` |
| ending a turn in a settlement | loses15 | 100% | `Trait Indebted_Barbarian > 0 and Trait CelticFeast = 5` |

</details>

---

### Elimiotes

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Elimiote_

> This man is a member of the Elimiotes Tribe

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Embraced Local Culture

Appears on family members — generals, governors, leaders · pulls against [Resists Local Culture](/Tarnholm/ris-wiki/wiki/traits-r#resists-local-culture), [Resists Local Culture](/Tarnholm/ris-wiki/wiki/traits-r#resists-local-culture-low-roman-hybridization), [Embraced Local Culture](/Tarnholm/ris-wiki/wiki/traits-e#embraced-local-culture-high-roman-hybridization), [Refuses Local Culture](/Tarnholm/ris-wiki/wiki/traits-r#refuses-local-culture), [Adopted Local Culture](/Tarnholm/ris-wiki/wiki/traits-a#adopted-local-culture) · never on 13 of the cultures.

**Effects:** -1 Unrest, +1 Influence

> The man has fully embraced the 'civilised' life, attending to the local feasts, making offerings to their gods, and speaking their language. He mixes with the local hellenic aristocracy, building deep alliances with many of them. He has become a bridge between worlds, fully immersing in the local ways while still commanding respect as a chief.

<details>
<summary>Cultures that never receive it (13)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 14 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness > 1 and HasResource greece` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness > 1 and HasResource aor_cretan` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness > 1 and HasResource aor_greek` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness > 1 and HasResource aor_libyan` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness > 1 and HasResource aor_macedonian` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness > 1 and HasResource ptolemaic` |
| ending a turn in a settlement | +2 | 30% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and Trait Selflessness > 1 and HasResource homeland_epirote` |
| ending a turn in a settlement | +2 | 20% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource greece` |
| ending a turn in a settlement | +2 | 20% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource aor_cretan` |
| ending a turn in a settlement | +2 | 20% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource aor_greek` |
| ending a turn in a settlement | +2 | 20% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource aor_libyan` |
| ending a turn in a settlement | +2 | 20% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource aor_macedonian` |
| ending a turn in a settlement | +2 | 20% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource ptolemaic` |
| ending a turn in a settlement | +2 | 20% | `Trait High_Hellenic_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Hellenic_Hybridization < 1 and HasResource homeland_epirote` |

</details>

---

### Embraced Local Culture (High Roman Hybridization)

Appears on family members — generals, governors, leaders · pulls against [Resists Local Culture](/Tarnholm/ris-wiki/wiki/traits-r#resists-local-culture), [Resists Local Culture](/Tarnholm/ris-wiki/wiki/traits-r#resists-local-culture-low-roman-hybridization), [Embraced Local Culture](/Tarnholm/ris-wiki/wiki/traits-e#embraced-local-culture), [Refuses Local Culture](/Tarnholm/ris-wiki/wiki/traits-r#refuses-local-culture), [Adopted Local Culture](/Tarnholm/ris-wiki/wiki/traits-a#adopted-local-culture) · never on 13 of the cultures.

**Effects:** -1 Unrest, +1 Influence

> This man has fully embraced the 'civilised' life. He wears their strange clothes, speaks their weird language with an almost incoherent accent, and even tries to make offerings to the local gods, though the priests can’t figure out what he’s saying.

<details>
<summary>Cultures that never receive it (13)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +2 | 20% | `Trait High_Roman_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Roman_Hybridization < 1 and Trait Selflessness > 1 and HasResource italy` |
| ending a turn in a settlement | +2 | 20% | `Trait High_Roman_Hybridization < 1 and Trait Migrating_Barbarian > 0 and Trait Low_Roman_Hybridization < 1 and HasResource italy` |

</details>

---

### Embraces Egyptian Culture

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence, -1 Unrest, +5 Training Units

> Unlike his predecessors who ruled from Alexandria as foreign kings, this man has embraced the ancient traditions of the Nile. By learning native Egyptian, taking part in Egyptian religious ceremonies and styling himself as a living god, he has bridged the gap between the Macedonian court and the Egyptian people.

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 10% | `Trait NaturalIntelligence > 3 and FactionType ptolemaic and Trait PublicFaith > 0 and Trait Embraced_Egyptian_Culture < 1 and Trait NaturalCharisma > 2 and IsFactionLeader and SettlementName Alexandria` |
| ending a turn in a settlement | +1 | 10% | `Trait NaturalIntelligence > 3 and FactionType ptolemaic and Trait Pious > 1 and Trait Embraced_Egyptian_Culture < 1 and Trait NaturalCharisma > 2 and IsFactionLeader and SettlementName Alexandria` |

</details>

---

### Emporionian

Appears on family members — generals, governors, leaders · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** +5 Trading · grants the epithet _of Emporion_

> This man is a citizen of Emporion, which means \"market\". Its name stems from its importance as a large regional economic centre. Emporion is the most important Greek colony on the Iberian Peninsula.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Emporionite

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Emporion_

> This man is from Emporion, a trade port and flax-working centre in north eastern Iberia.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 18 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = athens and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = athens and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = athens and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = syracuse and RandomPercent < 4` |
| when offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = syracuse and RandomPercent < 4` |
| lesser general offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = syracuse and RandomPercent < 4` |
| when offered for marriage | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = seleucid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = seleucid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = seleucid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = ptolemaic and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = ptolemaic and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = ptolemaic and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = antigonid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = antigonid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Emporion = antigonid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType emporion and Trait GreekCityAssigned < 1 and RandomPercent < 40` |
| when offered for adoption | +1 | 100% | `FactionType emporion and Trait GreekCityAssigned < 1 and RandomPercent < 40` |
| lesser general offered for adoption | +1 | 100% | `FactionType emporion and Trait GreekCityAssigned < 1 and RandomPercent < 40` |

</details>

---

### Encheleians

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Encheleian_

> This man hails from the Encheleians, the "eel-men", an Illyrian tribe who inhabit the territory south of Rhizon, between the Ardiaei and the Labeatae.

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Encourages Local Culture

Appears on family members — generals, governors, leaders · **2** levels · pulls against [Tolerates Local Culture](/Tarnholm/ris-wiki/wiki/traits-t#tolerates-local-culture) · cannot fall back below level 3 · never on 10 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Encourages Local Culture** | 4 | -1 Unrest |
| **Embraces Local Culture** | 9 | -2 Unrest |

<details>
<summary>What the game says at each level</summary>

**Encourages Local Culture** — This man started encouraging the local culture of the region he is governing. Under his rule, freedom of cult is granted, and natives can be found in positions of high prestige, albeit not frequently. Such a decision is part of a rational policy of the ruling class, aimed at controlling the most troubled subjugated regions where our culture has not yet fully inserted in the locals.

**Embraces Local Culture** — This man has fully embraced the local culture: he funds festivals and local cults, and encourages the men in his retinue to marry indigenous women to strengthen the ties between the natives and the ruling class. He even dresses in local fashion in public circumstances. His actions may look suspicious to some, but he swears it’s all part of his strategy, one that involves a lot of drinking and dancing, apparently.


</details>

<details>
<summary>Cultures that never receive it (10)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian)

</details>

<details>
<summary>How it is gained — 11 triggers, ending a turn in a settlement, on holding games (2 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 2% | `not FactionType seleucid and Trait AttunedGovernor > 0 and Trait LikesLocalCulture < 2 and Trait Xenophobia < 1 and Trait Pompous < 1 and Trait Temperament > 2 and Trait Selflessness > 2 and DistanceCapital > 150 and not…` |
| ending a turn in a settlement | +1 | 2% | `not FactionType seleucid and Trait AttunedGovernor > 0 and Trait LikesLocalCulture < 2 and Trait Xenophilia > 1 and Trait Temperament > 2 and Trait Selflessness > 2 and Trait Pompous < 1 and DistanceCapital > 150 and not…` |
| ending a turn in a settlement | +1 | 5% | `not FactionType seleucid and Trait AttunedGovernor > 0 and DistanceCapital > 150 and Trait Pompous < 1 and Trait LikesLocalCulture < 2 and Trait Temperament > 3 and Trait Interested_Languages > 1 and not SettlementBuildi…` |
| ending a turn in a settlement | +1 | 5% | `not FactionType seleucid and Trait AttunedGovernor > 0 and DistanceCapital > 150 and Trait Pompous < 1 and Trait LikesLocalCulture < 2 and Trait Pragmatic > 0 and Trait Xenophobia < 1 and not SettlementBuildingExists = g…` |
| ending a turn in a settlement | loses4 | 100% | `not FactionType seleucid and Trait LikesLocalCulture = 1 and SettlementBuildingExists = gov4` |
| ending a turn in a settlement | loses9 | 100% | `not FactionType seleucid and Trait LikesLocalCulture = 2 and SettlementBuildingExists = gov4` |
| on holding games | +1 | 10% | `Trait AttunedGovernor > 0 and DistanceCapital > 150 and Trait Pompous < 1 and Trait LikesLocalCulture < 2 and Trait Xenophobia < 1` |
| ending a turn in a settlement | +1 | 2% | `FactionType seleucid and Trait Strategos_Autokrator > 0 and Trait DislikesLocalCulture < 1 and Trait LikesLocalCulture < 2 and Trait Temperament > 3 and Trait Selflessness > 2 and HasResource aor_asian` |
| ending a turn in a settlement | +1 | 5% | `FactionType seleucid and Trait Strategos_Autokrator > 0 and HasResource aor_asian and Trait DislikesLocalCulture < 1 and Trait LikesLocalCulture < 2 and Trait Temperament > 3 and Trait Selflessness > 2` |
| ending a turn in a settlement | +1 | 5% | `FactionType seleucid and Trait Strategos_Autokrator > 0 and HasResource aor_asian and Trait DislikesLocalCulture < 1 and Trait LikesLocalCulture < 2 and Trait Temperament > 3 and Trait Xenophilia > 0` |
| ending a turn in a settlement | +1 | 5% | `FactionType seleucid and Trait Strategos_Autokrator > 0 and HasResource aor_asian and Trait DislikesLocalCulture < 1 and Trait LikesLocalCulture < 2 and Trait NaturalIntelligence > 1 and Trait Pragmatic > 0` |

</details>

---

### Endirudini

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Endirudinian_

> This man hails from the minor Illyrian tribe of the Endirudini, located north of the Ardiaei.

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Endless Speaker

Appears on family members — generals, governors, leaders · pulls against [Tedious Speaker](/Tarnholm/ris-wiki/wiki/traits-t#tedious-speaker), [Overdramatic Orator](/Tarnholm/ris-wiki/wiki/traits-o#overdramatic-orator) · at most **1** character may hold it.

**Effects:** +1 Influence, -1 Troop Morale

> This general is infamous for his long-winded speeches. Whether addressing troops or guests at a banquet, he never knows when to stop.

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `Trait NaturalCharisma > 3 and Trait RhetoricSkill > 1 and Trait Temperament > 3 and Trait Endless_Talker < 1 and Trait Reclusive < 2 and Trait Aloof < 1 and Trait BoringSpeaker < 1 and Attribute Influence >= 5` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalCharisma > 3 and Trait PoeticSkill > 1 and Trait Temperament > 3 and Trait Endless_Talker < 1 and Trait Reclusive < 2 and Trait Aloof < 1 and Trait BoringSpeaker < 1 and Attribute Influence >= 5` |

</details>

---

### Enemy Camp Captured

Appears on family members — generals, governors, leaders · **2** levels · pulls against Move On · cannot fall back below level 3.

| Level | At points | Effects |
|---|---:|---|
| **Enemy Camp Captured** | 1 | +1 Troop Morale |
| **War Treasury Captured** | 2 | +1 Troop Morale |

<details>
<summary>What the game says at each level</summary>

**Enemy Camp Captured** — Our brave troops have not only repulsed the enemy attack but also captured their camp, harvesting plentiful spoils!

**War Treasury Captured** — Our brave troops have not only repulsed the enemy attack but also captured their camp together with the full war treasury!


</details>

<details>
<summary>How it is gained — 2 triggers, after a battle</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| after a battle | +1 | 100% | `IsGeneral and not WasAttacker and WonBattle and PercentageEnemyKilled > 40` |
| after a battle | +1 | 45% | `IsGeneral and not WasAttacker and WonBattle and PercentageEnemyKilled > 40` |

</details>

---

### Enemy Camp Captured (EnemyCampCaptured)

Appears on family members — generals, governors, leaders · **2** levels · pulls against Move On · cannot fall back below level 3.

| Level | At points | Effects |
|---|---:|---|
| **Enemy Camp Captured** | 1 | +1 Troop Morale |
| **Enemy Treasury Captured** | 2 | +1 Troop Morale |

<details>
<summary>What the game says at each level</summary>

**Enemy Camp Captured** — The battle is over and our victorious troops have captured the enemy camp, gathering plentiful spoils.

**Enemy Treasury Captured** — Fortune smiled upon us, our troops have not only captured the camp of vanquished enemies, but also taken their war treasury.


</details>

<details>
<summary>How it is gained — 2 triggers, after a battle</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| after a battle | +1 | 100% | `IsGeneral and WasAttacker and WonBattle and PercentageEnemyKilled > 40` |
| after a battle | +1 | 45% | `IsGeneral and WasAttacker and WonBattle and PercentageEnemyKilled > 40` |

</details>

---

### Enemy Right Hand

Appears on family members — generals, governors, leaders · at most **8** characters may hold it · never on 19 of the cultures.

**Effects:** +1 Influence, +1 Command, +2 Training Units

> In a brutal battle against a strong warrior, this man emerged victorious, severing his enemy’s right hand, the one that once wielded a weapon. This trophy, gruesome as it may be, has earned him great respect among his kin. The dismembered hand is displayed prominently at feasts, a reminder to others that his victories are absolute.

<details>
<summary>Cultures that never receive it (19)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 4 triggers, after a battle, on capturing a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| after a battle | +2 | 5% | `WonBattle and BattleSuccess > clear and PercentageEnemyKilled > 35 and GeneralFoughtInCombat and BattleOdds > 0.9 and FactionType edeta and Trait IberianHand < 1 and Trait LenientJustice < 2` |
| after a battle | +2 | 5% | `WonBattle and BattleSuccess > clear and PercentageEnemyKilled > 35 and GeneralFoughtInCombat and BattleOdds > 0.9 and FactionType arevaci and Trait IberianHand < 1 and Trait LenientJustice < 2` |
| on capturing a settlement | +2 | 2% | `WonBattle and FactionType edeta and Trait IberianHand < 1` |
| on capturing a settlement | +2 | 2% | `WonBattle and FactionType arevaci and Trait IberianHand < 1` |

</details>

---

### Engineer

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Inferior Engineer](/Tarnholm/ris-wiki/wiki/traits-i#inferior-engineer) · cannot fall back below level 2 · never on 1 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Engineer** | 1 | +20 Siege Engineering |
| **Superior Engineer** | 3 | +1 Siege Attack, +40 Siege Engineering |
| **Master Engineer** · epithet _the Engineer_ | 6 | +2 Siege Attack, +80 Siege Engineering |

<details>
<summary>What the game says at each level</summary>

**Engineer** — This man has demonstrated a good grasp of the tactics of military engineering and puts it to good use.

**Superior Engineer** — This man has an eye for engineering and the tactical sense to apply his skills during sieges.

**Master Engineer** — This man is blessed with a masterful command of the arts of the military engineer. He can easily turn a pile of rocks into an impenetrable fortress, or reduce one to rubble.


</details>

<details>
<summary>Cultures that never receive it (1)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian)

</details>

Retinue whose arrival is tied to this trait: [Ctesibius](/Tarnholm/ris-wiki/wiki/ancillaries-c#ctesibius), [Hydraulic Engineer](/Tarnholm/ris-wiki/wiki/ancillaries-h#hydraulic-engineer), [Inventor](/Tarnholm/ris-wiki/wiki/ancillaries-i#inventor), [Lucius Cornelius Balbus](/Tarnholm/ris-wiki/wiki/ancillaries-l#lucius-cornelius-balbus), [Philo Mechanicus](/Tarnholm/ris-wiki/wiki/ancillaries-p#philo-mechanicus), [Priest of Kothar](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Thot](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Vulcan](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods).

<details>
<summary>How it is gained — 9 triggers, ending a turn in a settlement, on coming of age, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 3% | `RemainingMPPercentage = 100 and SettlementBuildingExists >= mines and RandomPercent < 40` |
| on coming of age | +1 | 10% | `Trait NaturalIntelligence > 3` |
| on coming of age | +1 | 6% | always |
| ending a turn in a settlement | +1 | 3% | `Trait NaturalIntelligence > 3 and Trait Ignorance < 1 and Trait CarthageEducation < 1 and Trait SyracuseEducation < 1 and Trait AthenianEducation < 1 and Trait Unschooled < 1 and SettlementName Syracuse and Trait TurnsAl…` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalIntelligence > 3 and RandomPercent < 10 and SettlementBuildingExists >= academy and Trait Ignorance < 1 and Trait Insane <= 1 and not RemasteredEducation and Trait TurnsAlive < 4` |
| ending a turn in a settlement | +1 | 2% | `Trait NaturalIntelligence > 3 and RandomPercent < 40 and SettlementBuildingExists >= academy and Trait Ignorance < 1 and Trait Insane <= 1 and RemasteredEducation and Trait TurnsAlive < 4` |
| at the end of the character's turn | +1 | 1% | `Trait Interested_Military > 1 and Trait NaturalEnergy > 3 and Attribute Command > 2 and Trait GeneralExperience > 2 and Trait Duty > 0` |
| at the end of the character's turn | +1 | 1% | `Trait GoodCommander > 1 and Trait NaturalEnergy > 3 and Attribute Command > 3 and Trait GeneralExperience > 2 and Trait Interested_Military < 3` |
| at the end of the character's turn | +1 | 1% | `Trait StrategicSkill > 1 and Trait NaturalEnergy > 3 and Attribute Command > 3 and Trait GeneralExperience > 2 and Trait Interested_Military < 3` |

</details>

---

### Engineering Schools

Appears on family members — generals, governors, leaders · **2** levels · at most **50** characters may hold it · never on 16 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Engineering Schools** | 1 | no stat effects |
| **Engineering Schools** | 16 | no stat effects |

<details>
<summary>What the game says at each level</summary>

**Engineering Schools** — This school encompasses various areas of expertise known to be evident in the Greek world, and will be available to non-barbarian nations in cities with a Greek cultural background.\n\nThese schools offer expertise as a 'Hoplourgos': Weapons Engineers, who are able to create weapons of war, ammo of any kind for them, and the ability to build katapults and ballista of all sizes.\n\nAnypsotes: Lifters, with the abiltiy to create gearworks and various pulleys for heavy lifting and if formation from the following schools of thought:\n\nKtesibios school of Engineering, who lived in Alexandria from 285-222BC, and created pumps, flame throwers, a pump for fighting fires, and bolt throwing devices.\n\nArchimedes school of engineering, who created the largest lithobolos katapeltes (stone throwing catapult), a large 'claw' to overturn enemy ships, and mirrors to focus light and burn ships.\n\nDionysios of Rhodos school of engineering, who created repeater bolt throwers, and various schools for besieging machines, sappers, counter-sieging techniques, irrigation canals, pumps, water wheels and all manner of devices.\n\nHe will have to spend 4 years (16-turns) in a city with an Academy or better to finish his learnings.

**Engineering Schools** — This man has completed a four year engineering school and may enter various Engineering professions.


</details>

<details>
<summary>Cultures that never receive it (16)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 5 triggers, ending a turn in a settlement, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 25% | `CultureType greek and not FactionType greeks and not Trait Ignorance > 0 and not Trait Administrative_Career > 0 and not Trait Financial_Career > 0 and not Trait Record_Keeping_Career > 0 and not Trait Archimedes_School_…` |
| ending a turn in a settlement | +1 | 6% | `CultureType greek and not Trait Ignorance > 0 and not Trait Archimedes_School_Engineering > 0 and SettlementBuildingExists >= academy and Trait NaturalIntelligence > 3` |
| on coming of age | +1 | 6% | `CultureType greek and not Trait Ignorance > 0 and SettlementBuildingExists >= academy and Trait NaturalIntelligence > 2` |
| on coming of age | +1 | 6% | `FactionType ptolemaic and SettlementBuildingExists >= academy and Trait NaturalIntelligence > 3` |
| ending a turn in a settlement | +1 | 100% | `Trait Archimedes_School_Engineering > 0 and SettlementBuildingExists >= academy and Trait NaturalIntelligence > 3` |

</details>

---

### Enjoys Luxury

Appears on family members — generals, governors, leaders · never on 21 of the cultures.

**Effects:** +5 Tax Collection

> This man has grown accustomed to the finer things his position affords him, fine clothes, fine jewellery, truly a life of luxury. There is little harm in it, most would say, though it marks him as a man for whom scarcity is someone else's problem.

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 1 trigger, when a building completes in the governed city</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when a building completes in the governed city | +1 | 40% | `SettlementBuildingFinished = marble_supply and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |

</details>

---

### Enjoys Urban Life

Appears on family members — generals, governors, leaders · pulls against [Prefers the Countryside](/Tarnholm/ris-wiki/wiki/traits-p#prefers-the-countryside), [Mocked by the Locals](/Tarnholm/ris-wiki/wiki/traits-m#mocked-by-the-locals), [Local Raider](/Tarnholm/ris-wiki/wiki/traits-l#local-raider) · at most **5** characters may hold it · never on 13 of the cultures.

**Effects:** -1 Unrest, +2 Influence

> Against all expectations, this man enjoys the life of the city, living in the most luxurious quarters, engaging in city politics, and mixing with local elites. He finds urban life invigorating and spends his afternoons trying to understand what people actually do in their free time, besides hunting.

<details>
<summary>Cultures that never receive it (13)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 5% | `IsGeneral and ( Trait Low_Hellenic_Hybridization > 0 or Trait High_Hellenic_Hybridization > 0 or Trait Low_Roman_Hybridization > 0 or Trait High_Roman_Hybridization > 0 or Trait Low_Cultural_Hybridization > 0 or Trait Hi…` |

</details>

---

### Enslaved Own Kin

Appears on family members — generals, governors, leaders · pulls against [Exterminated Own Kin](/Tarnholm/ris-wiki/wiki/traits-e#exterminated-own-kin).

**Effects:** -2 Influence, +1 Unrest, +20 Looting

> Through the repeated enslavement of his own kin, living freely in foreign lands, this man has brought great shame and dishonor upon his name.

<details>
<summary>How it is gained — 5 triggers, enslave population</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| enslave population | +1 | 100% | `TargetFactionCultureType greek and Trait EnslavedAllies < 1 and CultureType greek` |
| enslave population | +1 | 100% | `TargetFactionCultureType w_hellenistic and Trait EnslavedAllies < 1 and CultureType w_hellenistic` |
| enslave population | +1 | 100% | `TargetFactionCultureType e_hellenistic and Trait EnslavedAllies < 1 and CultureType e_hellenistic` |
| enslave population | +1 | 100% | `TargetFactionCultureType carthaginian and Trait EnslavedAllies < 1 and CultureType carthaginian` |
| enslave population | +1 | 100% | `TargetFactionCultureType roman and Trait EnslavedAllies < 1 and CultureType roman` |

</details>

---

### Eordaians

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Eordaian_

> This man is a member of the Eordaians Tribe

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Epeiros Apollonian

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Apollonia Epeiros_

> This man is from Apollonia Epeiros, formerly called Gylakeia after its founder Gylax of Corinth. Its name was changed when the tyranny of Corinth collapsed and was replaced by a more democratic faction.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 15 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = athens and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = athens and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = athens and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = syracuse and RandomPercent < 4` |
| when offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = syracuse and RandomPercent < 4` |
| lesser general offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = syracuse and RandomPercent < 4` |
| when offered for marriage | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = seleucid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = seleucid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = seleucid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = ptolemaic and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = ptolemaic and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = ptolemaic and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = antigonid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = antigonid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Apollonia-Epeiros = antigonid and RandomPercent < 3` |

</details>

---

### Ephebian

Appears on family members — generals, governors, leaders · **2** levels · never on 16 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Ephebian** | 1 | no stat effects |
| **Ephebian** | 2 | no stat effects |

<details>
<summary>What the game says at each level</summary>

**Ephebian** — The ephebus or ephebos (singular), ephebi (plural); "one approaching manhood". Among the Greeks, a young citizen from eighteen to twenty years of age, during which he was occupied chiefly with garrison (military) duty. The process, called  'Epheban' means literally in Greek: epi- "at, upon" plus hebe- "early manhood". One source suggests that in ancient Athens (335 B.C.), an ephebe was a young citizen undergoing physical and military training. To be a citizen, it was necessary that every legitimate son of Athenian parentage who had reached the age of eighteen had to be enrolled in an ephebic college and undergo its two year course of rigorous training in military and civic duties and activities. For RS2, this is used as a model for Greek states other than the Spartans. Because of RTW limitations, this process is completed when a young man comes of age.\nIn states other than Sparta, the purpose of education was to produce citizens trained in the arts, and to prepare citizens for both peace and war.

**Ephebian** — The ephebus or ephebos (singular), ephebi (plural); "one approaching manhood". Among the Greeks, a young citizen from eighteen to twenty years of age, during which he was occupied chiefly with garrison (military) duty. The process, called  'Epheban' means literally in Greek: epi- "at, upon" plus hebe- "early manhood". One source suggests that in ancient Athens (335 B.C.), an ephebe was a young citizen undergoing physical and military training. To be a citizen, it was necessary that every legitimate son of Athenian parentage who had reached the age of eighteen had to be enrolled in an ephebic college and undergo its two year course of rigorous training in military and civic duties and activities. For RS2, this is used as a model for Greek states other than the Spartans. Because of RTW limitations, this process is completed when a young man comes of age.\nIn states other than Sparta, the purpose of education was to produce citizens trained in the arts, and to prepare citizens for both peace and war.


</details>

<details>
<summary>Cultures that never receive it (16)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Ephesian

Appears on family members — generals, governors, leaders · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** +1 Influence · grants the epithet _of Ephesus_

> This man is a citizen of Ephesus. This Ionian city is the location of the famous Temple of Artemis, one of the Seven Wonders of the World as well as being the largest building of the ancient world.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Ephesian (Ephesos)

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Ephesos_

> This man is from Ephesos, the oldest and largest city of Ionia. Like most Ionians, the Ephesians were reputedly hedonistic and deceitful, as is demonstraded by the use of the proverb "Ephesian letters", though some thought certain Ephesian letters to be a magic formula. The Artemis temple of Ephesos is regarded as a wonder.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 12 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Ephesos = athens and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Ephesos = athens and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Ephesos = athens and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Ephesos = seleucid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Ephesos = seleucid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Ephesos = seleucid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Ephesos = ptolemaic and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Ephesos = ptolemaic and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Ephesos = ptolemaic and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Ephesos = antigonid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Ephesos = antigonid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Ephesos = antigonid and RandomPercent < 3` |

</details>

---

### Ephor

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Former Ephors](/Tarnholm/ris-wiki/wiki/traits-f#former-ephors) · at most **5** characters may hold it · cannot fall back below level 4 · never on 14 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Ephor** | 1 | +1 Influence |
| **Ephor** | 2 | +2 Influence |
| **Former Ephors** | 3 | -2 Influence |

<details>
<summary>What the game says at each level</summary>

**Ephor** — This man has been elected to the ephorate of Sparta. The ephorate of Sparta consisted of five Spartiate "Overseers", selected annually by the Assembly (Ecclesia). Any Spartiate could be a Ephor. They had financial, judicial, and administrative powers--even over the Kings and Gerontes. Two Ephors always went with a king on campaign to control arrogance and to protect the interests of the whole State. They also managed a kind of 'Secret Service' called the Krypteia.\n\nAccording to Plutarch, every autumn, the ephors would 'pro forma' declare war on the helot population so that any Spartan citizen could kill a helot without fear of blood guilt.\n\nThe Ephors did not have to kneel down before the Kings of Sparta and were highly regarded by the citizens, because of the importance of their powers, and because of the holy role they earned throughout their functions. Cleomenes III abolished the ephors in 227 BC, but they were restored by the Macedonian king Antigonus III Doson after the Battle of Sellasia. The position existed into the 2nd century AD when it was probably abolished by the Roman Emperor Hadrian.

**Ephor** — This man has been elected to the ephorate of Sparta. The ephorate of Sparta consisted of five Spartiate "Overseers", selected annually by the Assembly (Ecclesia). Any Spartiate could be a Ephor. They had financial, judicial, and administrative powers--even over the Kings and Gerontes. Two Ephors always went with a king on campaign to control arrogance and to protect the interests of the whole State. They also managed a kind of 'Secret Service' called the Krypteia.\n\nAccording to Plutarch, every autumn, the ephors would 'pro forma' declare war on the helot population so that any Spartan citizen could kill a helot without fear of blood guilt.\n\nThe Ephors did not have to kneel down before the Kings of Sparta and were highly regarded by the citizens, because of the importance of their powers, and because of the holy role they earned throughout their functions. Cleomenes III abolished the ephors in 227 BC, but they were restored by the Macedonian king Antigonus III Doson after the Battle of Sellasia. The position existed into the 2nd century AD when it was probably abolished by the Roman Emperor Hadrian.

**Former Ephors** — The man has finished his term as a member of the ephorate of Sparta. By law, he may never serve again.


</details>

<details>
<summary>Cultures that never receive it (14)</summary>

[Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian)

</details>

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 5% | `IsGeneral and not IsFactionLeader and not IsFactionHeir and Trait Spartiates = 1 and Trait Krypteia = 1 and Trait Ephors = 0 and Trait Former_Ephors = 0` |
| at the end of the character's turn | +1 | 100% | `IsGeneral and FactionType sparta and Trait Ephors > 0` |

</details>

---

### Epidamnian

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Epidamnos_

> This man is from Epidamnos, a colony in Illyria established by Corinthians and Korkyrans in cooperation with the local Taulantii. The internal struggle of the oligarchs and democrats enlisted the help of either of the two mother cities and Thucydides tells us this was a cause for the Peloponnesian War.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 15 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = athens and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = athens and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = athens and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = syracuse and RandomPercent < 4` |
| when offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = syracuse and RandomPercent < 4` |
| lesser general offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = syracuse and RandomPercent < 4` |
| when offered for marriage | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = seleucid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = seleucid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = seleucid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = ptolemaic and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = ptolemaic and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = ptolemaic and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = antigonid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = antigonid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = antigonid and RandomPercent < 3` |

</details>

---

### Epidaurian

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Epidauros_

> This man is from Epidauros, named after the son of the god Apollo himself. This city is best known for its healing sanctuary and the Sanctuary of Asclepius nearby.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 15 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = athens and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = athens and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = athens and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = syracuse and RandomPercent < 4` |
| when offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = syracuse and RandomPercent < 4` |
| lesser general offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = syracuse and RandomPercent < 4` |
| when offered for marriage | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = seleucid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = seleucid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = seleucid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = ptolemaic and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = ptolemaic and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = ptolemaic and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = antigonid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = antigonid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epidamnos = antigonid and RandomPercent < 3` |

</details>

---

### Epidemic of Cholera

Appears on family members — generals, governors, leaders · pulls against Removing Traits.

**Effects:** -3 Troop Morale, -4 Movement Points, -3 Attack, -3 Defence, -3 Siege Attack, -3 Siege Defence, -2 Personal Security

> The Gods must have cursed us! The contamination of food by human faeces has caused an epidemic of cholera among this army. Dehydrated by their incessant diarrhoea and emesis, and prey to severe muscle cramps, some soldiers have succumbed to illness after only a few hours. The survivors can only pray for the strength to stand up again, let alone fight.

<details>
<summary>How it is gained — 2 triggers, at the start of the character's turn (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | loses1 | 100% | `Trait Cholera = 1` |
| at the start of the character's turn | +1 | 100% | `Trait Epidemics = 1 and Trait Cholera < 1 and Trait Typhus < 1 and Trait SwampFever < 1 and Trait Dysentery < 1 and RandomPercent < 21` |

</details>

---

### Epidemic of Dysentery

Appears on family members — generals, governors, leaders · pulls against Removing Traits.

**Effects:** -3 Troop Morale, -4 Movement Points, -2 Attack, -2 Defence, -2 Siege Attack, -2 Siege Defence, -2 Personal Security

> Cursed by the Gods, the poor hygiene conditions within this army have led to the onset of dysentery. Fever, stomach cramps, and the smell, oh, the smell! Now, a significant number of soldiers are unable to fight and will need some time to rest before being afresh operational.

<details>
<summary>How it is gained — 2 triggers, at the start of the character's turn (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | loses1 | 100% | `Trait Dysentery = 1` |
| at the start of the character's turn | +1 | 100% | `Trait Epidemics = 1 and Trait Cholera < 1 and Trait Typhus < 1 and Trait SwampFever < 1 and Trait Dysentery < 1` |

</details>

---

### Epidemic of Swamp Fever

Appears on family members — generals, governors, leaders · pulls against Removing Traits.

**Effects:** -3 Troop Morale, -4 Movement Points, -3 Attack, -3 Defence, -3 Siege Attack, -3 Siege Defence, -2 Personal Security

> The Gods must have cursed us! With the arrival of strong heats, wetlands have dried up around this settlement, thus leading to the formation of stagnant waters infested with insects, which have finally brought swamp fever among this army. Affected soldiers are exhausted and suffer from fever and headaches so that they will be of no assistance on the battlefield for a while.

<details>
<summary>How it is gained — 2 triggers, at the start of the character's turn (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | loses1 | 100% | `Trait SwampFever = 1` |
| at the start of the character's turn | +1 | 100% | `Trait Epidemics = 1 and Trait Cholera < 1 and Trait Typhus < 1 and Trait SwampFever < 1 and Trait Dysentery < 1 and RandomPercent < 25` |

</details>

---

### Epidemic of Typhus

Appears on family members — generals, governors, leaders · pulls against Removing Traits.

**Effects:** -3 Troop Morale, -4 Movement Points, -3 Attack, -3 Defence, -3 Siege Attack, -3 Siege Defence, -2 Personal Security

> The Gods must have cursed us! Infected with lice, this army is currently facing a typhus epidemic. Soldiers are suffering from strong fever and headaches, while skin rashes are appearing here and there on their bodies. Coughing and vomiting amidst their chills, they will not have a long time to wait to know whether they will survive or not.

<details>
<summary>How it is gained — 2 triggers, at the start of the character's turn (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | loses1 | 100% | `Trait Typhus = 1` |
| at the start of the character's turn | +1 | 100% | `Trait Epidemics = 1 and Trait Cholera < 1 and Trait Typhus < 1 and Trait SwampFever < 1 and Trait Dysentery < 1 and RandomPercent < 21` |

</details>

---

### Epimanes

Appears on family members — generals, governors, leaders · at most **2** characters may hold it · never on 17 of the cultures.

**Effects:** -1 Law, -1 Management, -1 Troop Morale, -3 Personal Security, -1 Influence · grants the epithet _Epimanes_

> Whether through eccentricity or genuine madness, 'Epimanes' (The Mad) has earned his title in spectacular fashion. He may charge an enemy alone or demand his troops attack the sea to confuse the gods of war. While his unpredictability unnerves allies and emboldens assassins, it also occasionally produces shocking victories, purely by accident, of course. Some say he is touched by the gods, others by sheer folly.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 5% | `IsGeneral and CultureType greek and Trait Insane > 1 and Trait Philometor < 1 and Trait Philadelphos < 1 and Trait Philopator < 1 and Trait Epimanes < 1 and Trait Tryphon < 1 and Trait Eusebes < 1 and Trait Dikaios < 1 a…` |

</details>

---

### Epiphanes

Appears on family members — generals, governors, leaders · at most **3** characters may hold it · never on 17 of the cultures.

**Effects:** +1 Influence, +10 Bribe Resistance · grants the epithet _Epiphanes_

> This man has been graced, or perhaps graced himself, with the title Epiphanes (God Manifest). Often reserved for kings who wish to remind their subjects (and enemies) of their celestial favour, the name implies that the gods walk among mortals, specifically, in his sandals. While grateful cities may applaud the title with fervour, some whisper that such divine claims are just as likely to attract lightning bolts as loyal subjects.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `IsFactionLeader and Trait PublicFaith >= 3 and Attribute Command >= 6 and Attribute Influence >= 6 and ( CultureType e_hellenistic or CultureType w_hellenistic or CultureType greek ) and Trait Aniketos < 1 and Trait Mono…` |

</details>

---

### Epirote

Appears on family members — generals, governors, leaders · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** +1 Command · grants the epithet _of Epirus_

> This man is from Epirus, a remote region of Greece proper, even though very religiously significant thanks to the Oracle of Zeus at Dodona which is second in importance only to Delphi. Its people are warriors, forged through endless raids and conflicts with the Illyrians to the north.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Epirote Culture

Appears on every character, agents included · pulls against [Dorian Culture](/Tarnholm/ris-wiki/wiki/traits-d#dorian-culture), [Ionian Culture](/Tarnholm/ris-wiki/wiki/traits-i#ionian-culture), [Arcadian Culture](/Tarnholm/ris-wiki/wiki/traits-a#arcadian-culture), [Aeolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#aeolian-culture), [Northwest Greek Culture](/Tarnholm/ris-wiki/wiki/traits-n#northwest-greek-culture), [Greco-Bactrian Culture](/Tarnholm/ris-wiki/wiki/traits-g#greco-bactrian-culture), [Indo-Greek Culture](/Tarnholm/ris-wiki/wiki/traits-i#indo-greek-culture), [Makedonian Culture](/Tarnholm/ris-wiki/wiki/traits-m#makedonian-culture), [Bosporan Culture](/Tarnholm/ris-wiki/wiki/traits-b#bosporan-culture), [Cypriot Greek Culture](/Tarnholm/ris-wiki/wiki/traits-c#cypriot-greek-culture), [Pamphylian Greek Culture](/Tarnholm/ris-wiki/wiki/traits-p#pamphylian-greek-culture), [Roman Culture](/Tarnholm/ris-wiki/wiki/traits-r#roman-culture), [Egyptian Culture](/Tarnholm/ris-wiki/wiki/traits-e#egyptian-culture), [Anatolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#anatolian-culture), [Mesopotamian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mesopotamian-culture), [Germanic Culture](/Tarnholm/ris-wiki/wiki/traits-g#germanic-culture), [Celtic Culture](/Tarnholm/ris-wiki/wiki/traits-c#celtic-culture), [Iberian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iberian-culture), [Scythian Culture](/Tarnholm/ris-wiki/wiki/traits-s#scythian-culture), [Thracian Culture](/Tarnholm/ris-wiki/wiki/traits-t#thracian-culture), [Illyrian Culture](/Tarnholm/ris-wiki/wiki/traits-i#illyrian-culture), [Phoenician Culture](/Tarnholm/ris-wiki/wiki/traits-p#phoenician-culture), [Libyan Culture](/Tarnholm/ris-wiki/wiki/traits-l#libyan-culture), [Indian](/Tarnholm/ris-wiki/wiki/traits-i#indian), [Iranian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iranian-culture), [Armenian Roots](/Tarnholm/ris-wiki/wiki/traits-a#armenian-roots), [Arab Roots](/Tarnholm/ris-wiki/wiki/traits-a#arab-roots), [Judaean Roots](/Tarnholm/ris-wiki/wiki/traits-j#judaean-roots), [Ethiopian Roots](/Tarnholm/ris-wiki/wiki/traits-e#ethiopian-roots), [Baltic Roots](/Tarnholm/ris-wiki/wiki/traits-b#baltic-roots), [Assyrian Roots](/Tarnholm/ris-wiki/wiki/traits-a#assyrian-roots), [Caucasian Roots](/Tarnholm/ris-wiki/wiki/traits-c#caucasian-roots), [Mysian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mysian-culture), [Lydian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lydian-culture), [Carian Culture](/Tarnholm/ris-wiki/wiki/traits-c#carian-culture), [Lycian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycian-culture), [Pamphylian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pamphylian-culture), [Pisidian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pisidian-culture), [Phrygian Culture](/Tarnholm/ris-wiki/wiki/traits-p#phrygian-culture), [Paphlagonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paphlagonian-culture), [Lycaonian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycaonian-culture), [Isaurian Culture](/Tarnholm/ris-wiki/wiki/traits-i#isaurian-culture), [Cilician](/Tarnholm/ris-wiki/wiki/traits-c#cilician), [Cappadocian Culture](/Tarnholm/ris-wiki/wiki/traits-c#cappadocian-culture), [Bithynian Culture](/Tarnholm/ris-wiki/wiki/traits-b#bithynian-culture), [Paeonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paeonian-culture), [Triballian Culture](/Tarnholm/ris-wiki/wiki/traits-t#triballian-culture), [Venetic Roots](/Tarnholm/ris-wiki/wiki/traits-v#venetic-roots), [Delmato-Pannonian Roots](/Tarnholm/ris-wiki/wiki/traits-d#delmato-pannonian-roots), [Dardanian Roots](/Tarnholm/ris-wiki/wiki/traits-d#dardanian-roots), [Liburnian Roots](/Tarnholm/ris-wiki/wiki/traits-l#liburnian-roots) · sons inherit it 1% of the time.

**Effects:** +1 [Epirote](/Tarnholm/ris-wiki/wiki/religions-epirote) belief

> This man is a proud Epirote, from the land known for producing kings like Pyrrhus, whose idea of winning involved a few too many losses, and where elephants are a valid battle tactic. The men here are as tough as their mountain homes.

<details>
<summary>How it is gained — 8 triggers, agent created, when offered for adoption, lesser general offered for adoption, when offered for marriage</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 100% | `AgentType = diplomat and Trait ReligionAssigned < 1 and FactionType epirus` |
| agent created | +1 | 100% | `AgentType = assassin and Trait ReligionAssigned < 1 and FactionType epirus` |
| agent created | +1 | 100% | `AgentType = spy and Trait ReligionAssigned < 1 and FactionType epirus` |
| when offered for adoption | +1 | 100% | `FactionType epirus and Trait BeingEpirote < 1 and Trait BeingMacedonian < 1 and Trait BeingDorian < 1 and Trait BeingIonian < 1 and Trait BeingAeolian < 1 and Trait BeingNorthwestGreek < 1` |
| lesser general offered for adoption | +1 | 100% | `FactionType epirus and Trait BeingEpirote < 1 and Trait BeingMacedonian < 1 and Trait BeingDorian < 1 and Trait BeingIonian < 1 and Trait BeingAeolian < 1 and Trait BeingNorthwestGreek < 1` |
| when offered for marriage | +1 | 100% | `FactionType epirus and Trait BeingEpirote < 1 and Trait BeingMacedonian < 1 and Trait BeingDorian < 1 and Trait BeingIonian < 1 and Trait BeingAeolian < 1 and Trait BeingNorthwestGreek < 1` |
| on coming of age | +1 | 100% | `FactionType epirus and Trait BeingEpirote < 1 and Trait BeingMacedonian < 1 and Trait BeingDorian < 1 and Trait BeingIonian < 1 and Trait BeingAeolian < 1 and Trait BeingNorthwestGreek < 1` |
| at the start of the character's turn | +1 | 100% | `FactionType epirus and Trait BeingEpirote < 1 and Trait BeingMacedonian < 1 and Trait BeingDorian < 1 and Trait BeingIonian < 1 and Trait BeingAeolian < 1 and Trait BeingNorthwestGreek < 1` |

</details>

---

### Episemos Elegktes Nomismaton

Appears on family members — generals, governors, leaders · never on 16 of the cultures.

**Effects:** +1 Trading

> This man has acquired a slave owned by the state whose job is to inspect all suspected fraudulent coins in circulation. Forged coins were a real problem in the past, and a crime punishable by death. Other penalties included confiscation of all merchandise that the fraudulent merchant carried, and 50 lashes if he was a slave.

<details>
<summary>Cultures that never receive it (16)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +2 | 12% | `CultureType greek and not IsFactionLeader and not IsFactionHeir and Trait City_Officials = 1 and not Trait GoodTrader > 1 and Trait Greek_Engineering_Career_2 = 0 and Trait Episemos_Elegktes_Nomismaton = 0 and Settlement…` |

</details>

---

### Episkopos Alexandrou

Appears on family members — generals, governors, leaders · pulls against [Returning Megas Alexandros](/Tarnholm/ris-wiki/wiki/traits-r#returning-megas-alexandros) · at most **1** character may hold it.

**Effects:** +2 Influence, -1 Unrest · grants the epithet _Episkopos Alexandrou_

> Strategos, in a ceremony never seen before, Alexandros has been returned and buried beside his ancestors. You now have been proclaimed Episkopos Alexandrou, "Guardian of Alexandros!"

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +2 | 100% | `Trait MakedonianAlexanderTombMission = 1 and SettlementName Pella` |

</details>

---

### Episkopos Alexandrou (SeleukidAlexandrosReturned)

Appears on family members — generals, governors, leaders · pulls against [Returning Megas Alexandros](/Tarnholm/ris-wiki/wiki/traits-r#returning-megas-alexandros-seleukidalexandertombmission) · at most **1** character may hold it.

**Effects:** +2 Influence, -1 Unrest · grants the epithet _Episkopos Alexandrou_

> Strategos, in a ceremony never seen before, Alexandros has been returned and buried beside his ancestors. You now have been proclaimed Episkopos Alexandrou, "Guardian of Alexandros!"

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +2 | 100% | `Trait SeleukidAlexanderTombMission = 1 and SettlementName Pella` |
| ending a turn in a settlement | +2 | 100% | `Trait SeleukidAlexanderTombMission = 1 and DiplomaticStanceFromCharacter antigonid = Allied` |

</details>

---

### Epistates Komes

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Ioeutes](/Tarnholm/ris-wiki/wiki/traits-i#ioeutes), [Komogrammateus](/Tarnholm/ris-wiki/wiki/traits-k#komogrammateus) · cannot fall back below level 5 · never on 16 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Epistates Komes** | 1 | +1 Management |
| **Poliarchos** | 8 | +1 Management |
| **Meridarchos** | 16 | +1 Management, +1 Influence |
| **Strategos Nomes** | 32 | +1 Management, +1 Influence |

<details>
<summary>What the game says at each level</summary>

**Epistates Komes** — This man is an Epistates Komes (town). An epistates in ancient Greece was any sort of superintendent or overseer. In Hellenistic kingdoms generally, an epistates is always connected with a subject district (a regional assembly), where the epistates, a resident representative, exercised control and collected taxes on behalf of the king..

**Poliarchos** — This man is a 'city lord', responsible for the good administration of the city.

**Meridarchos** — This man is a 'district officer', responsible for the good admininstration of district. This would be a county in the Ptolemaic state (Nome), a Satrapy in the Seleucid Empire, and an Eparcheia for other Greek states.

**Strategos Nomes** — This man is now a regional administrator, which carries a great deal of responsibility for the management of the nation. He could also be called a Nomarches in Egypt, a Satrapes in Seleucid, or an Eparchos in other states.


</details>

<details>
<summary>Cultures that never receive it (16)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 5 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 20% | `Trait Scholarly > 0 and CultureType greek and not FactionType greeks and not Trait Ignorance > 0 and not Trait Administrative_Career > 0 and not Trait Financial_Career > 0 and not Trait Record_Keeping_Career > 0 and not …` |
| ending a turn in a settlement | +1 | 2% | `Trait Administrative_Career > 0 and SettlementBuildingExists = academy and RandomPercent < 45` |
| ending a turn in a settlement | +1 | 2% | `Trait Financial_Career > 0 and SettlementBuildingExists = centralized_mint and RandomPercent < 45` |
| ending a turn in a settlement | +1 | 5% | `Trait Administrative_Career > 0 and SettlementBuildingExists >= scriptorium and RandomPercent < 45` |
| ending a turn in a settlement | +1 | 3% | `Trait Administrative_Career > 0 and Trait Duty > 0 and SettlementBuildingExists = academy and RandomPercent < 45` |

</details>

---

### Epistrategos

Appears on family members — generals, governors, leaders · at most **2** characters may hold it · never on 16 of the cultures.

**Effects:** +1 Command, +1 Influence, +1 Management, +2 Training Units

> In Egypt, the unique office and title of Epistrategos ("over-general") was created in the early 2nd century BC, which survived intact into the Roman Empire. Two such existed, one for the Chora (Lower Egypt except for Alexandria) and one for the Thebaid, acting as viceroys controlling the subordinate strategoi of the nomes.

<details>
<summary>Cultures that never receive it (16)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 20% | `IsGeneral and FactionType ptolemaic and Attribute Influence >= 2 and Trait GeneralExperience > 3 and Trait Epistrategos = 0` |

</details>

---

### Epizephyrian Lokrian

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Locris_

> This man is from Lokroi Epizephyrioi, once a stout ally of Dionysios I Syracuse, who married a local woman called Doris.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 15 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = athens and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = athens and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = athens and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = syracuse and RandomPercent < 4` |
| when offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = syracuse and RandomPercent < 4` |
| lesser general offered for adoption | +1 | 100% | `FactionType syracuse and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = syracuse and RandomPercent < 4` |
| when offered for marriage | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = seleucid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = seleucid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = seleucid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = ptolemaic and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = ptolemaic and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = ptolemaic and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = antigonid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = antigonid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Epizephyrian_Locri = antigonid and RandomPercent < 3` |

</details>

---

### Equestrian

Appears on family members — generals, governors, leaders · pulls against [Patrician](/Tarnholm/ris-wiki/wiki/traits-p#patrician), [Plebeian](/Tarnholm/ris-wiki/wiki/traits-p#plebeian) · never on 21 of the cultures.

**Effects:** +1 Cavalry Command

> This man has been born into a family of lower Roman aristocrats, belonging to the esteemed ordo equester (Equestrian Order), a category of privileged citizens such as officers, rich landowners or men of wealth. Distinguished by their entitlement to a horse, provided by the Roman state, the equestrians form the sole native cavalry contingents of the Roman Republican army. Though not as politically dominant as the patricians, they are important for providing new blood in the Senate.

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 13 triggers, at the start of the character's turn, on coming of age, when offered for adoption, when offered for marriage</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | +2 | 25% | `IsGeneral and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 ) and Trait Plebeian = 0 and Trait Equestrian = 0 and Trait Patrician = 0` |
| at the start of the character's turn | +2 | 33% | `IsGeneral and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 ) and Trait Plebeian = 0 and Trait Equestrian = 0 and Trait Patrician = 0` |
| at the start of the character's turn | +2 | 45% | `IsGeneral and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 ) and Trait Plebeian = 0 and Trait Equestrian = 0 and Trait Patrician = 0` |
| at the start of the character's turn | +2 | 20% | `IsGeneral and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 ) and Trait Plebeian = 0 and Trait Equestrian = 0 and Trait Patrician = 0` |
| at the start of the character's turn | +2 | 70% | `IsGeneral and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 ) and Trait Plebeian = 0 and Trait Equestrian = 0 and Trait Patrician = 0` |
| on coming of age | +2 | 100% | `FatherTrait Patrician = 1 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |
| when offered for adoption | +2 | 100% | `FatherTrait Equestrian = 1 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 ) and Trait Plebeian = 1 and not Trait Patrician = 1` |
| when offered for marriage | +2 | 100% | `FatherTrait Equestrian = 1 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 ) and Trait Plebeian = 1 and not Trait Patrician = 1` |
| at the end of the character's turn | +2 | 75% | `IsGeneral and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 ) and Trait Plebeian = 0 and Trait Equestrian = 0 and Trait Patrician = 0` |
| at the end of the character's turn | +3 | 100% | `CultureType roman and Trait Mercatores = 3 and Trait Civil_Career_Restriction > 1 and Trait Tribune_Plebs = 0 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |
| at the end of the character's turn | +3 | 100% | `CultureType roman and Trait Negotiatores = 3 and Trait Civil_Career_Restriction > 1 and Trait Tribune_Plebs = 0 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |
| at the end of the character's turn | +3 | 100% | `Trait Plebeian = 1 and Trait Equestrian = 0 and Trait Patrician = 0 and Trait Dona > 0 and Trait Plebeian_Military_Tree > 4 and Trait EquoPublicoExornatus = 0` |
| at the end of the character's turn | +3 | 100% | `Trait Plebeian = 1 and Trait Equestrian = 0 and Trait Patrician = 0 and Trait Dona > 1 and Trait Plebeian_Military_Tree > 3 and Trait EquoPublicoExornatus = 0` |

</details>

---

### Equo Publico Exornatus

Appears on family members — generals, governors, leaders · never on 21 of the cultures.

**Effects:** no stat effects

> This man has been admitted to the equestrian rank due to his bravery and skills in battle.

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 4 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 100% | `CultureType roman and Trait Mercatores = 3 and Trait Civil_Career_Restriction > 1 and Trait Tribune_Plebs = 0 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |
| at the end of the character's turn | +1 | 100% | `CultureType roman and Trait Negotiatores = 3 and Trait Civil_Career_Restriction > 1 and Trait Tribune_Plebs = 0 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |
| at the end of the character's turn | +1 | 100% | `Trait Plebeian = 1 and Trait Equestrian = 0 and Trait Patrician = 0 and Trait Dona > 0 and Trait Plebeian_Military_Tree > 4 and Trait EquoPublicoExornatus = 0` |
| at the end of the character's turn | +1 | 100% | `Trait Plebeian = 1 and Trait Equestrian = 0 and Trait Patrician = 0 and Trait Dona > 1 and Trait Plebeian_Military_Tree > 3 and Trait EquoPublicoExornatus = 0` |

</details>

---

### Erythraian

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Erythrai_

> This man is from Ertythrai, an affluent port city off the coast of Anatolia and member of the Ionian League. It was named after its founder, Erythros, and suffered badly during the Ionian Revolt against Persia.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 12 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Erythrai = athens and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Erythrai = athens and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Erythrai = athens and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Erythrai = seleucid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Erythrai = seleucid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Erythrai = seleucid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Erythrai = ptolemaic and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Erythrai = ptolemaic and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Erythrai = ptolemaic and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Erythrai = antigonid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Erythrai = antigonid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Erythrai = antigonid and RandomPercent < 3` |

</details>

---

### Espionage

Appears on family members — generals, governors, leaders · **3** levels.

| Level | At points | Effects |
|---|---:|---|
| **Espionage** | 12 | +2 Training Agents, +1 Line of Sight |
| **Espionage Expert** | 25 | +4 Training Agents, +2 Line of Sight |
| **Spy Master** · epithet _the Cunning_ | 40 | +6 Training Agents, +3 Line of Sight |

<details>
<summary>What the game says at each level</summary>

**Espionage** — This man understands the need for spies, having sent them against his enemies many times.

**Espionage Expert** — This man has a superior understanding of the power of facts, of half-truths and of lies, and is able to see through them.

**Spy Master** — This man is an artist with information, able to sift the whole truth from convincing falsehoods with the merest scraps of evidence.


</details>

Retinue whose arrival is tied to this trait: [Spymaster](/Tarnholm/ris-wiki/wiki/ancillaries-s#spymaster).

<details>
<summary>How it is gained — 1 trigger, when ordered on a spying mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when ordered on a spying mission | +1 | 20% | always |

</details>

---

### Estate Owner

Appears on family members — generals, governors, leaders · **4** levels · pulls against Removing Traits, [Burdened with Debt](/Tarnholm/ris-wiki/wiki/traits-b#burdened-with-debt) · cannot fall back below level 1 · never on 17 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Estate Owner** | 3 | +2 Trading |
| **Large Estate** | 20 | +4 Trading, +1 Influence |
| **Great Estate** | 40 | +6 Trading, +2 Influence, +1 Squalor |
| **Huge Estate** | 60 | +10 Trading, +3 Influence, +1 Farming, +2 Squalor |

<details>
<summary>What the game says at each level</summary>

**Estate Owner** — Within the territories controled by Carthage, this man owns a medium estate, which reflects the size of his wealth and power. Every day, a few hundreds of slaves and Libyans work for him.

**Large Estate** — This man owns a large estate which reflects the size of his wealth and power. His vast lands yield ever-growing profits, tended to by hundreds of slaves and Libyans under his authority.

**Great Estate** — This man owns a great amount of lands across all the regions dominated by the Carthaginians. Its great extension and plentiful harvest reflects the size of his powerful wealth and growing influence. Harvested from these extensive lands flows a bountiful income, managed by numerous slaves, Libyans, and capable citizens under his authority.

**Huge Estate** — This man owns one of the largest estates across all the regions and peoples dominated by the Carthaginians and it's a source of fierce pride among his family. Thousands of slaves and Libyans plant and harvest the crops that bring him enormous profit while many renowned and capable citizens help him manage the fields. As such, he is respected and envied by the other nobleman for this great wealth.


</details>

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

Retinue whose arrival is tied to this trait: [Aristocrat Merchant](/Tarnholm/ris-wiki/wiki/ancillaries-a#aristocrat-merchant), [Aristocrat Merchant](/Tarnholm/ris-wiki/wiki/ancillaries-a#aristocrat-merchant-aristocrat-merchant2), [Aristocrat Merchant](/Tarnholm/ris-wiki/wiki/ancillaries-a#aristocrat-merchant-aristocrat-merchant3), [Chief of Estimated Costs](/Tarnholm/ris-wiki/wiki/ancillaries-c#chief-of-estimated-costs), [Chief of the Trade Agents](/Tarnholm/ris-wiki/wiki/ancillaries-c#chief-of-the-trade-agents), [Estate Manager](/Tarnholm/ris-wiki/wiki/ancillaries-e#estate-manager), [Garrison Commander](/Tarnholm/ris-wiki/wiki/ancillaries-g#garrison-commander), [Man of Sidon](/Tarnholm/ris-wiki/wiki/ancillaries-m#man-of-sidon), [Man of Sidon](/Tarnholm/ris-wiki/wiki/ancillaries-m#man-of-sidon-sidon-man2), [Man of Sidon](/Tarnholm/ris-wiki/wiki/ancillaries-m#man-of-sidon-sidon-man3), [Market Inspector](/Tarnholm/ris-wiki/wiki/ancillaries-m#market-inspector).

<details>
<summary>How it is gained — 53 triggers, when offered for adoption, on coming of age, lesser general offered for adoption, when offered for marriage</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for adoption | +1 | 70% | `FactionType carthage and Trait Punic_Citizen = 0 and Trait Numidian_Nobleman = 0` |
| when offered for adoption | +10 | 35% | `FactionType carthage and Trait Punic_Citizen = 0 and Trait Numidian_Nobleman = 0` |
| when offered for adoption | +10 | 30% | `FactionType carthage and Trait Punic_Citizen = 0 and Trait Numidian_Nobleman = 0` |
| on coming of age | +1 | 80% | `FactionType carthage and FatherTrait Carthaginian_Aristocrat = 1` |
| on coming of age | +10 | 45% | `FactionType carthage and FatherTrait Carthaginian_Aristocrat = 1` |
| on coming of age | +10 | 30% | `FactionType carthage and FatherTrait Carthaginian_Aristocrat = 1` |
| when offered for adoption | +1 | 80% | `FactionType carthage and FatherTrait Carthaginian_Aristocrat = 1` |
| when offered for adoption | +10 | 35% | `FactionType carthage and FatherTrait Carthaginian_Aristocrat = 1` |
| when offered for adoption | +10 | 20% | `FactionType carthage and FatherTrait Carthaginian_Aristocrat = 1` |
| lesser general offered for adoption | +1 | 80% | `FactionType carthage and FatherTrait Carthaginian_Aristocrat = 1` |
| lesser general offered for adoption | +10 | 25% | `FactionType carthage and FatherTrait Carthaginian_Aristocrat = 1` |
| lesser general offered for adoption | +10 | 20% | `FactionType carthage and FatherTrait Carthaginian_Aristocrat = 1` |
| when offered for marriage | +1 | 60% | `FactionType carthage and Trait Carthaginian_Aristocrat = 0` |
| when offered for marriage | +10 | 35% | `FactionType carthage and Trait Carthaginian_Aristocrat = 0` |
| when offered for marriage | +10 | 20% | `FactionType carthage and Trait Carthaginian_Aristocrat = 0` |
| ending a turn in a settlement | +1 | 1% | `FactionType carthage and Trait EstatesC = 0 and Trait Wealthy > 0 and Trait Carthaginian_Aristocrat > 0 and Trait Carthage_Disgrace < 1` |
| ending a turn in a settlement | +1 | 15% | `FactionType carthage and Trait EstatesC > 0 and Trait Carthaginian_Aristocrat > 0 and Trait Carthage_Disgrace < 1 and Trait NoPoliticsSkill < 1 and Trait AttunedGovernor > 0` |
| when a building completes in the governed city | +2 | 80% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Citizens > 0 and Trait Ignorance < 1 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| when a building completes in the governed city | +2 | 30% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Citizens > 0 and Trait Ignorance < 1 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| when a building completes in the governed city | +2 | 10% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Citizens > 0 and Trait Ignorance < 1 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| when a building completes in the governed city | +2 | 10% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Citizens > 0 and Trait Ignorance < 1 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| when a building completes in the governed city | +2 | 15% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Citizens > 0 and Trait Ignorance < 1 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| when a building completes in the governed city | +2 | 10% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Citizens > 0 and Trait Ignorance < 1 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| when a building completes in the governed city | +2 | 5% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Citizens > 0 and Trait Ignorance < 1 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| when a building completes in the governed city | +2 | 80% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Aristocrat > 0 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| when a building completes in the governed city | +3 | 50% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Aristocrat > 0 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| when a building completes in the governed city | +3 | 50% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Aristocrat > 0 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| when a building completes in the governed city | +3 | 40% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Aristocrat > 0 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| when a building completes in the governed city | +3 | 30% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Aristocrat > 0 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| when a building completes in the governed city | +3 | 30% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Aristocrat > 0 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| when a building completes in the governed city | +3 | 20% | `SettlementBuildingFinished >= irrigation_ditches and Trait Carthaginian_Aristocrat > 0 and Trait Carthage_Disgrace < 1 and FactionType carthage` |
| ending a turn in a settlement | +1 | 15% | `FactionType carthage and Trait EstatesC > 0 and Trait ICERating >= 4 and Trait GoodAdministrator > 0 and Trait Carthaginian_Citizens > 0 and Trait Ignorance < 1 and Trait Carthage_Disgrace < 1` |
| ending a turn in a settlement | +1 | 25% | `FactionType carthage and Trait EstatesC > 0 and Trait GoodFarmer > 0 and Trait GoodAdministrator > 0 and Trait Carthaginian_Aristocrat > 0 and Trait Ignorance < 1 and Trait Carthage_Disgrace < 1` |
| ending a turn in a settlement | +1 | 15% | `FactionType carthage and Trait EstatesC > 0 and Trait GoodFarmer > 0 and Trait GoodAdministrator > 0 and Trait Carthaginian_Aristocrat > 0 and Trait Ignorance < 1 and Trait Carthage_Disgrace < 1` |
| ending a turn in a settlement | +1 | 8% | `FactionType carthage and Trait WifeFamilyWealth = 5 and Trait Ignorance < 1 and Trait Carthage_Disgrace < 1` |
| ending a turn in a settlement | +1 | 10% | `FactionType carthage and Trait WifeFamilyWealth = 6 and Trait Carthage_Disgrace < 1` |
| ending a turn in a settlement | +1 | 15% | `FactionType carthage and Trait EstatesC > 0 and Trait GoodFarmer > 1 and Trait Wealthy > 1 and Trait Carthaginian_Aristocrat > 0 and Treasury > 80000 and Trait Ignorance < 1 and Trait Carthage_Disgrace < 1` |
| ending a turn in a settlement | +1 | 15% | `FactionType carthage and Trait GoodAdministrator > 0 and Trait Carthaginian_Citizens > 0 and Trait Ignorance < 1 and Trait NaturalIntelligence > 2 and Trait Carthage_Disgrace < 1` |
| ending a turn in a settlement | +1 | 20% | `FactionType carthage and Trait GoodAdministrator > 0 and Trait Carthaginian_Aristocrat > 0 and Trait Ignorance < 1 and Trait NaturalIntelligence > 2 and Trait Carthage_Disgrace < 1 and Trait Wealthy > 1` |
| on marriage | +5 | 20% | `FactionType carthage and Trait WifeFamilyWealth > 3 and Trait EstatesC > 0 and Trait Carthaginian_Aristocrat > 0` |
| on marriage | +5 | 10% | `FactionType carthage and Trait WifeFamilyWealth > 3 and Trait EstatesC > 0 and Trait Carthaginian_Aristocrat > 0` |
| on marriage | +5 | 20% | `FactionType carthage and Trait WifeFamilyWealth > 3 and Trait EstatesC > 0 and Trait Carthaginian_Aristocrat > 0` |
| on marriage | +5 | 10% | `FactionType carthage and Trait WifeFamilyWealth > 3 and Trait EstatesC > 0 and Trait Carthaginian_Aristocrat > 0` |
| on marriage | +4 | 10% | `FactionType carthage and Trait WifeFamilyWealth > 3 and Trait EstatesC > 0 and Trait Carthaginian_Aristocrat > 0` |
| on marriage | +3 | 10% | `FactionType carthage and Trait WifeFamilyWealth > 3 and Trait EstatesC > 0 and Trait Carthaginian_Aristocrat > 0` |
| on marriage | +3 | 10% | `FactionType carthage and Trait WifeFamilyWealth > 3 and Trait EstatesC > 0 and Trait Carthaginian_Aristocrat > 0` |
| on marriage | +3 | 10% | `FactionType carthage and Trait WifeFamilyWealth > 3 and Trait EstatesC > 0 and Trait Carthaginian_Aristocrat > 0` |
| on marriage | +1 | 25% | `Trait WifeFamilyWealth > 3 and Trait EstatesC < 1 and FactionType carthage` |
| on marriage | +5 | 10% | `Trait WifeFamilyWealth > 3 and Trait EstatesC < 1 and FactionType carthage` |
| on marriage | +5 | 25% | `Trait WifeFamilyWealth > 3 and Trait EstatesC < 1 and FactionType carthage` |
| on marriage | +5 | 15% | `Trait WifeFamilyWealth > 3 and Trait EstatesC < 1 and FactionType carthage` |
| on marriage | +3 | 15% | `Trait WifeFamilyWealth > 3 and Trait EstatesC < 1 and FactionType carthage` |
| on marriage | +3 | 10% | `Trait WifeFamilyWealth > 3 and Trait EstatesC < 1 and FactionType carthage` |

</details>

---

### Ethiopian Roots

Appears on every character, agents included · **3** levels · pulls against [Roman Culture](/Tarnholm/ris-wiki/wiki/traits-r#roman-culture), Greek Culture, [Egyptian Culture](/Tarnholm/ris-wiki/wiki/traits-e#egyptian-culture), [Anatolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#anatolian-culture), [Mesopotamian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mesopotamian-culture), [Germanic Culture](/Tarnholm/ris-wiki/wiki/traits-g#germanic-culture), [Celtic Culture](/Tarnholm/ris-wiki/wiki/traits-c#celtic-culture), [Iberian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iberian-culture), [Scythian Culture](/Tarnholm/ris-wiki/wiki/traits-s#scythian-culture), [Thracian Culture](/Tarnholm/ris-wiki/wiki/traits-t#thracian-culture), [Illyrian Culture](/Tarnholm/ris-wiki/wiki/traits-i#illyrian-culture), [Phoenician Culture](/Tarnholm/ris-wiki/wiki/traits-p#phoenician-culture), [Libyan Culture](/Tarnholm/ris-wiki/wiki/traits-l#libyan-culture), [Indian](/Tarnholm/ris-wiki/wiki/traits-i#indian), [Iranian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iranian-culture), [Armenian Roots](/Tarnholm/ris-wiki/wiki/traits-a#armenian-roots), [Arab Roots](/Tarnholm/ris-wiki/wiki/traits-a#arab-roots), [Judaean Roots](/Tarnholm/ris-wiki/wiki/traits-j#judaean-roots), [Baltic Roots](/Tarnholm/ris-wiki/wiki/traits-b#baltic-roots), [Assyrian Roots](/Tarnholm/ris-wiki/wiki/traits-a#assyrian-roots), [Caucasian Roots](/Tarnholm/ris-wiki/wiki/traits-c#caucasian-roots), [Mysian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mysian-culture), [Lydian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lydian-culture), [Carian Culture](/Tarnholm/ris-wiki/wiki/traits-c#carian-culture), [Lycian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycian-culture), [Pamphylian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pamphylian-culture), [Pisidian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pisidian-culture), [Phrygian Culture](/Tarnholm/ris-wiki/wiki/traits-p#phrygian-culture), [Paphlagonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paphlagonian-culture), [Lycaonian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycaonian-culture), [Isaurian Culture](/Tarnholm/ris-wiki/wiki/traits-i#isaurian-culture), [Cilician](/Tarnholm/ris-wiki/wiki/traits-c#cilician), [Cappadocian Culture](/Tarnholm/ris-wiki/wiki/traits-c#cappadocian-culture), [Bithynian Culture](/Tarnholm/ris-wiki/wiki/traits-b#bithynian-culture), [Paeonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paeonian-culture), [Triballian Culture](/Tarnholm/ris-wiki/wiki/traits-t#triballian-culture), [Venetic Roots](/Tarnholm/ris-wiki/wiki/traits-v#venetic-roots), [Delmato-Pannonian Roots](/Tarnholm/ris-wiki/wiki/traits-d#delmato-pannonian-roots), [Dardanian Roots](/Tarnholm/ris-wiki/wiki/traits-d#dardanian-roots), [Liburnian Roots](/Tarnholm/ris-wiki/wiki/traits-l#liburnian-roots), [Cypriot Greek Culture](/Tarnholm/ris-wiki/wiki/traits-c#cypriot-greek-culture), [Makedonian Culture](/Tarnholm/ris-wiki/wiki/traits-m#makedonian-culture) · sons inherit it 1% of the time · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Ethiopian Roots** | 1 | +1 [Ethiopian](/Tarnholm/ris-wiki/wiki/religions-ethiopian) belief |
| **True Ethiopian** | 5 | +1 Farming, +1 [Ethiopian](/Tarnholm/ris-wiki/wiki/religions-ethiopian) belief |
| **Respected Ethiopian** | 12 | +1 Command, +1 Hit Points, +1 Farming, +1 Fertility, +2 Bribe Resistance, +1 [Ethiopian](/Tarnholm/ris-wiki/wiki/religions-ethiopian) belief |

<details>
<summary>What the game says at each level</summary>

**Ethiopian Roots** — This man is Ethiopian, and proud of it. Coming from a land of rugged highlands, he knows a thing or two about surviving in tough terrains, whether it’s mountains or rival armies.

**True Ethiopian** — He’s as Ethiopian as injera and strong enough to farm under the sweltering sun. A true son of the land, he’s got the grit to bring in a harvest and the wisdom to know when the Nile’s about to flood, just don’t ask him to dig irrigation ditches himself.

**Respected Ethiopian** — Among Ethiopians, this man’s word is law, and his crops grow just by looking at them. Known for his commanding presence and his ability to survive in battle as well as in the fields. His land grows greener, and children multiply, probably because of all the farming...


</details>

<details>
<summary>How it is gained — 40 triggers, on coming of age, when offered for adoption, lesser general offered for adoption, when offered for marriage</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FatherTrait BeingEthiopian > 0` |
| on coming of age | +2 | 17% | `FatherTrait BeingEthiopian > 0` |
| when offered for adoption | +1 | 50% | `FactionLeaderTrait BeingEthiopian > 0 and FactionType ptolemaic` |
| when offered for adoption | +2 | 17% | `FactionLeaderTrait BeingEthiopian > 0 and FactionType ptolemaic` |
| when offered for adoption | +1 | 10% | `FactionLeaderTrait BeingJudaean > 0 and FactionType ptolemaic` |
| when offered for adoption | +2 | 17% | `FactionLeaderTrait BeingJudaean > 0 and FactionType ptolemaic` |
| when offered for adoption | +1 | 100% | `FactionLeaderTrait BeingEthiopian > 0 and Trait BeingMacedonian < 1 and Trait BeingEgyptian < 1 and Trait BeingEthiopian < 1 and Trait BeingJudaean < 1 and FactionType ptolemaic` |
| lesser general offered for adoption | +1 | 60% | `FactionLeaderTrait BeingEthiopian > 0 and FactionType ptolemaic` |
| lesser general offered for adoption | +2 | 17% | `FactionLeaderTrait BeingEthiopian > 0 and FactionType ptolemaic` |
| lesser general offered for adoption | +1 | 100% | `FactionLeaderTrait BeingEthiopian > 0 and Trait BeingMacedonian < 1 and Trait BeingEgyptian < 1 and Trait BeingEthiopian < 1 and Trait BeingJudaean < 1 and FactionType ptolemaic` |
| when offered for marriage | +1 | 15% | `FactionLeaderTrait BeingMacedonian > 0 and FactionType ptolemaic` |
| when offered for marriage | +1 | 30% | `FactionLeaderTrait BeingEthiopian > 0 and FactionType ptolemaic` |
| when offered for marriage | +2 | 17% | `FactionLeaderTrait BeingEthiopian > 0 and FactionType ptolemaic` |
| when offered for marriage | +1 | 10% | `FactionLeaderTrait BeingJudaean > 0 and FactionType ptolemaic` |
| when offered for marriage | +1 | 100% | `FactionLeaderTrait BeingEthiopian > 0 and Trait BeingMacedonian < 1 and Trait BeingEgyptian < 1 and Trait BeingEthiopian < 1 and Trait BeingJudaean < 1 and FactionType ptolemaic` |
| agent created | +1 | 100% | `AgentType = diplomat and Trait ReligionAssigned < 1 and FactionType kush` |
| agent created | +1 | 100% | `AgentType = assassin and Trait ReligionAssigned < 1 and FactionType kush` |
| agent created | +1 | 100% | `AgentType = spy and Trait ReligionAssigned < 1 and FactionType kush` |
| on coming of age | +1 | 100% | `FatherTrait BeingEthiopian > 0` |
| on coming of age | +2 | 17% | `FatherTrait BeingEthiopian > 0` |
| when offered for adoption | +1 | 10% | `FactionType saba and FactionLeaderTrait BeingArab > 0` |
| when offered for adoption | +1 | 70% | `FactionType saba and FactionLeaderTrait BeingEthiopian > 0` |
| when offered for adoption | +2 | 17% | `FactionType saba and FactionLeaderTrait BeingEthiopian > 0` |
| lesser general offered for adoption | +1 | 20% | `FactionType saba and FactionLeaderTrait BeingArab > 0` |
| when offered for marriage | +1 | 25% | `FactionType saba and FactionLeaderTrait BeingArab > 0` |
| leader ordered bribery | +2 | 25% | `FactionType egypt and Trait BeingEthiopian > 0` |
| refuse bribe | +3 | 50% | `FactionType egypt and Trait BeingEthiopian > 0` |
| after a battle | +1 | 15% | `IsGeneral and WonBattle and FactionType egypt and Trait BeingEthiopian > 0` |
| on capturing a settlement | +1 | 25% | `FactionType egypt and Trait BeingEthiopian > 0` |
| leader destroyed faction | +3 | 100% | `FactionType egypt and Trait BeingEthiopian > 0` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEthiopian > 0 and Trait Brave > 2` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEthiopian > 0 and Trait PoliticsSkill > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEthiopian > 0` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEthiopian > 0 and Trait GoodMiner > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEthiopian > 0 and Trait CapturedEagle > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEthiopian > 0 and Trait KindRuler > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEthiopian > 0 and Trait Generous > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEthiopian > 0 and Trait GoodInfantryGeneral > 1` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEthiopian > 0 and Trait GoodCommander > 2` |
| at the end of the character's turn | +1 | 3% | `FactionType egypt and Trait BeingEthiopian > 0 and Trait GoodAmbusher > 1` |

</details>

---

### Euboean

Appears on family members — generals, governors, leaders · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** +1 Farming · grants the epithet _of Euboea_

> This man is from the island of Euboea, the breadbasket of Hellas and a strategic area to control the Aegean. This island has very rich farmland and much commerce.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Eucratid

Appears on family members — generals, governors, leaders · sons inherit it 1% of the time · never on 9 of the cultures.

**Effects:** +1 Influence, +1 Fertility

> This man is a direct descendant from the Eucratid dynasty. His linage grants him privileges and influence over ordinary men.

<details>
<summary>Cultures that never receive it (9)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Eukairos

Appears on family members — generals, governors, leaders · at most **3** characters may hold it · never on 17 of the cultures.

**Effects:** +1 Attack · grants the epithet _Eukairos_

> This man's well-timed actions, launching attacks or making decisions at the precise moment to ensure success has earned him the nickname 'the Opportune'. His strategies are less about brute force and more about exploiting weaknesses at the right time. Whether on the battlefield or in the political arena, his actions always leave his rivals wondering, "Why didn’t we think of that?"

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 5% | `IsGeneral and CultureType greek and Trait NaturalEnergy > 3 and Trait GoodCommander > 0 and Trait NaturalIntelligence > 3 and ( Trait Hierax = 0 or Trait Aniketos < 1 or Trait Monophthalmus < 1 or Trait Kalos < 1 or Trai…` |

</details>

---

### Eurgetes

Appears on family members — generals, governors, leaders · at most **2** characters may hold it · never on 17 of the cultures.

**Effects:** -1 Unrest, -1 Squalor, -5 Tax Collection · grants the epithet _Eurgetes_

> This man’s acts of kindness and generosity have earned him the title Eurgetes (Benefactor). Be it funding theatres, hosting lavish games, or distributing bread to the masses, his generosity binds cities to his name. Of course, not all generosity is without motive, after all, a well-fed population is a loyal one. His subjects adore him, his treasurers despair at the costs, and his legacy grows as large as the public granaries he funds.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 4 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `Trait Selflessness > 4 and CultureType greek and Trait GoodAdministrator > 1 and Trait Generous >= 2 and Trait Eurgetes = 0 and IsFactionLeader and Trait Euergetism < 1 and Trait DislikesLocalCulture < 1` |
| ending a turn in a settlement | +1 | 1% | `Trait Selflessness > 4 and CultureType greek and Trait GoodAdministrator > 1 and Trait Generous >= 2 and Trait Eurgetes = 0 and IsFactionHeir and Trait Euergetism < 1 and Trait DislikesLocalCulture < 1` |
| ending a turn in a settlement | +1 | 1% | `Trait Selflessness > 4 and CultureType w_hellenistic and Trait GoodAdministrator > 1 and Trait Generous >= 2 and Trait Eurgetes = 0 and IsFactionLeader and Trait Euergetism < 1 and Trait DislikesLocalCulture < 1` |
| ending a turn in a settlement | +1 | 1% | `Trait Selflessness > 4 and CultureType w_hellenistic and Trait GoodAdministrator > 1 and Trait Generous >= 2 and Trait Eurgetes = 0 and IsFactionHeir and Trait Euergetism < 1 and Trait DislikesLocalCulture < 1` |

</details>

---

### Eurypontid Dynasty

Appears on family members — generals, governors, leaders · pulls against [Agiad Dynasty](/Tarnholm/ris-wiki/wiki/traits-a#agiad-dynasty) · never on 14 of the cultures.

**Effects:** no stat effects

> Sparta was unusual among Greek city-states in that it maintained its kingship past the Archaic age. It was even more unusual in that it had two kings simultaneously, coming from two separate lines. According to tradition, the two lines, the Agiads and Eurypontids, were respectively descended from the twins Eurysthenes and Procles, the descendants of Heracles who supposedly conquered Sparta two generations after the Trojan War. The Agiad line was regarded as being senior to the Eurypontid line. Although there are lists of the earlier purported Kings of Sparta, there is little evidence for the existence of any kings before the middle of the 6th century BC or so. Spartan kings received a recurring posthumous hero cult like that of the Dorian kings of Cyrene.

<details>
<summary>Cultures that never receive it (14)</summary>

[Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian)

</details>

<details>
<summary>How it is gained — 1 trigger, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +4 | 100% | `FactionType sparta and Trait Spartiates > 0 and FatherTrait Eurypontids > 0` |

</details>

---

### Eusebes

Appears on family members — generals, governors, leaders · at most **2** characters may hold it · never on 17 of the cultures.

**Effects:** +1 Influence · grants the epithet _Eusebes_

> This man's has added the epithet of "Eusebes" ('Pious') to his name. He is known for his piety and from this day forward in all official documents he will have this epithet added to his name. This is a common royal epithet among Hellenistic monarchs.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait Pious > 2 and CultureType greek and Attribute Influence > 5 and ( Trait Hierax = 0 or Trait Aniketos < 1 or Trait Monophthalmus < 1 or Trait Kalos < 1 or Trait Poliorketes < 1 or Trait Pogon < 1 or Trait Keraunos <…` |

</details>

---

### Eutaksian

Appears on family members — generals, governors, leaders · pulls against [Pezon Taksies](/Tarnholm/ris-wiki/wiki/traits-p#pezon-taksies) · never on 16 of the cultures.

**Effects:** +1 Attack

> This man, with his veteran trainer, has won a 'laurela war' in war training with thureoi shields, so he can himself instruct his troops how to fight orderly on the battlefield, especially in close fighting.

<details>
<summary>Cultures that never receive it (16)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 60% | `Trait Gymnasiarches = 1 and Trait Pezon_Taksies = 0 and Trait Eutaksian = 0 and SettlementBuildingExists = academy and SettlementBuildingExists = stone_amphitheatre` |

</details>

---

### Euthydemid

Appears on family members — generals, governors, leaders · sons inherit it 1% of the time · never on 9 of the cultures.

**Effects:** +1 Influence, +1 Fertility

> This man is a direct descendant from the Euthydemid dynasty. His linage grants him privileges and influence over ordinary men.

<details>
<summary>Cultures that never receive it (9)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Ex Aedile

Appears on family members — generals, governors, leaders · pulls against [Aedile](/Tarnholm/ris-wiki/wiki/traits-a#aedile).

**Effects:** +1 Law

> This man used to hold the office of aedile.

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Ex Censor

Appears on family members — generals, governors, leaders · pulls against [Censor](/Tarnholm/ris-wiki/wiki/traits-c#censor).

**Effects:** +1 Influence

> This man used to hold the office of censor.

<details>
<summary>How it is gained — 1 trigger, on leaving office</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on leaving office | +2 | 100% | `HasOffice Censor` |

</details>

---

### Ex Consul

Appears on family members — generals, governors, leaders · pulls against [Consul](/Tarnholm/ris-wiki/wiki/traits-c#consul).

**Effects:** +1 Command

> This man used to hold the office of consul.

<details>
<summary>How it is gained — 1 trigger, on leaving office</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on leaving office | +2 | 100% | `HasOffice Consul` |

</details>

---

### Ex Pontifex Maximus

Appears on family members — generals, governors, leaders · pulls against [Office of Pontifex Maximus](/Tarnholm/ris-wiki/wiki/traits-o#office-of-pontifex-maximus).

**Effects:** +1 Influence

> This man used to hold the office of pontifex maximus.

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Ex Praetor

Appears on family members — generals, governors, leaders · pulls against [Praetor](/Tarnholm/ris-wiki/wiki/traits-p#praetor).

**Effects:** +1 Law

> This man used to hold the office of praetor.

<details>
<summary>How it is gained — 1 trigger, on leaving office</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on leaving office | +2 | 100% | `HasOffice Praetor` |

</details>

---

### Ex Quaestor

Appears on family members — generals, governors, leaders · pulls against [Quaestor](/Tarnholm/ris-wiki/wiki/traits-q#quaestor).

**Effects:** +1 Influence

> This man used to hold the office of quaestor.

<details>
<summary>How it is gained — 1 trigger, on leaving office</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on leaving office | +2 | 100% | `HasOffice Quaestor` |

</details>

---

### Excellent Warrior Values

Appears on family members — generals, governors, leaders · pulls against [Demonstrated Warrior Values](/Tarnholm/ris-wiki/wiki/traits-d#demonstrated-warrior-values), [Ignored Warrior Values](/Tarnholm/ris-wiki/wiki/traits-i#ignored-warrior-values) · never on 19 of the cultures.

**Effects:** +1 Influence, +1 Command, +1 Fertility

> This man belongs to the warrior aristocracy of his people by birth, clinging tightly to his prominent position, like the vigorous arm holds the mortifying spear, he dreams of a beautiful death on the battlefield and bravely answers to the values of his people. He has made it through his rites of passage with excellence, becoming a great man in his own right and a member of his community whose agonistic lifestyle gathers admiration and pride in times of both peace and war.

<details>
<summary>Cultures that never receive it (19)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 12 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption, after a battle</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `CultureType celtiberian and Trait Adequate_Warrior_Values < 1 and Trait Demonstrated_Warrior_Values < 1` |
| when offered for adoption | +1 | 100% | `CultureType celtiberian and Trait Adequate_Warrior_Values < 1 and Trait Demonstrated_Warrior_Values < 1` |
| lesser general offered for adoption | +1 | 100% | `CultureType celtiberian and Trait Adequate_Warrior_Values < 1 and Trait Demonstrated_Warrior_Values < 1` |
| after a battle | +2 | 100% | `WonBattle and BattleSuccess > average and GeneralFoughtInCombat and Trait CeltiberianValues = 1` |
| general devastates tile | +2 | 20% | `Trait CeltiberianValues = 1 and InEnemyLands and Trait NaturalEnergy > 2` |
| at the end of the character's turn | +2 | 10% | `Trait CeltiberianValues = 1 and Trait NaturalEnergy > 2 and RemainingMPPercentage < 35` |
| at the end of the character's turn | +2 | 30% | `Trait CeltiberianValues = 1 and Trait NaturalEnergy > 4 and RemainingMPPercentage < 35` |
| on capturing a settlement | +2 | 100% | `Trait CeltiberianValues = 1 and Trait NaturalEnergy > 2 and RemainingMPPercentage < 35` |
| after a battle | +2 | 100% | `WonBattle and BattleSuccess > average and GeneralFoughtInCombat and GeneralHPLostRatioinBattle > 0.3 and Trait CeltiberianValues = 1` |
| enslave population | +2 | 100% | `Trait CeltiberianValues = 1` |
| exterminate population | +2 | 100% | `Trait CeltiberianValues = 1` |
| at the end of the character's turn | +2 | 10% | `Trait CeltiberianValues = 1 and Trait Brave > 1` |

</details>

---

### Exceptional Iberian Adult

Appears on family members — generals, governors, leaders · pulls against [Iberian Adult](/Tarnholm/ris-wiki/wiki/traits-i#iberian-adult) · never on 19 of the cultures.

**Effects:** +1 Influence, +2 Line of Sight

> This man has completed his rite of passage in Iberia and become a full-fledged adult in Iberian society. His success in passing these traditional rites was notable due to his physical prowess, and thus he has gained a certain measure of respect amongst his people for his exceptional success in passing these rites. Through the local rites of passage of his homeland, this aristocrat learned how to became a real man able to bear a weapon, ride a horse and fight with valour.

<details>
<summary>Cultures that never receive it (19)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +2 | 30% | `CultureType iberian and Trait IberianRite > 0 and Trait Iberian_Rite_Passed < 1 and Trait Iberian_Rite_Success < 1 and Trait NaturalEnergy > 2` |

</details>

---

### Exterminated Own Kin

Appears on family members — generals, governors, leaders · pulls against [Enslaved Own Kin](/Tarnholm/ris-wiki/wiki/traits-e#enslaved-own-kin).

**Effects:** -3 Influence, -1 Unrest, +1 Command, +10 Looting

> It takes a certain kind of man to see his own people, or worse, his own cousins, and decide that putting them to the sword is the best course of action. This act of infamy has left this man feared, and marked him as a villain among his own kin.

<details>
<summary>How it is gained — 5 triggers, exterminate population</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| exterminate population | +1 | 100% | `TargetFactionCultureType greek and Trait ExterminatedAllies < 1 and CultureType greek` |
| exterminate population | +1 | 100% | `TargetFactionCultureType w_hellenistic and Trait ExterminatedAllies < 1 and CultureType w_hellenistic` |
| exterminate population | +1 | 100% | `TargetFactionCultureType e_hellenistic and Trait ExterminatedAllies < 1 and CultureType e_hellenistic` |
| exterminate population | +1 | 100% | `TargetFactionCultureType carthaginian and Trait ExterminatedAllies < 1 and CultureType carthaginian` |
| exterminate population | +1 | 100% | `TargetFactionCultureType roman and Trait ExterminatedAllies < 1 and CultureType roman` |

</details>

---

### Extroverted

Appears on every character, agents included · **2** levels · pulls against [Socially Awkward](/Tarnholm/ris-wiki/wiki/traits-s#socially-awkward), [Reserved](/Tarnholm/ris-wiki/wiki/traits-r#reserved), [Gloomy](/Tarnholm/ris-wiki/wiki/traits-g#gloomy), [Distrusts Outsiders](/Tarnholm/ris-wiki/wiki/traits-d#distrusts-outsiders) · at most **80** characters may hold it · cannot fall back below level 3.

| Level | At points | Effects |
|---|---:|---|
| **Extroverted** | 1 | +1 Public Security, +1 Influence |
| **Gregarious** | 2 | +2 Influence, +2 Public Security |

<details>
<summary>What the game says at each level</summary>

**Extroverted** — Chatty and sociable, this man only finds himself comfortable in the company of others. His need for constant social interaction can be trying and improper at times, but at least his followers know who he is.

**Gregarious** — This man is truly friendly, he has a natural talent for making those around him feel relaxed and at ease. His genuine enjoyment of their company makes sure that those he commands both know and like him. A sure method of maintaining loyalty and morale.


</details>

Retinue whose arrival is tied to this trait: [Dyshomilos](/Tarnholm/ris-wiki/wiki/ancillaries-d#dyshomilos), [Lakonian Hounds](/Tarnholm/ris-wiki/wiki/ancillaries-l#lakonian-hounds).

<details>
<summary>How it is gained — 28 triggers, on coming of age, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 20% | `FatherTrait NaturalCharisma > 3 and Trait NaturalCharisma < 5` |
| on coming of age | +1 | 10% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| on coming of age | +1 | 10% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for marriage | +1 | 20% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for marriage | +1 | 10% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for marriage | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for marriage | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for adoption | +1 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy > 2` |
| when offered for adoption | +1 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for adoption | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for adoption | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| lesser general offered for adoption | +1 | 25% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| lesser general offered for adoption | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| on coming of age | +1 | 5% | `Trait STRating < 1 and Trait Selflessness = 4 and Trait Temperament = 5` |
| on coming of age | +1 | 5% | `Trait STRating < 1 and Trait Selflessness = 4 and Trait Temperament = 4` |
| on coming of age | +1 | 5% | `Trait STRating < 1 and Trait Selflessness = 5 and Trait Temperament = 4` |
| on coming of age | +2 | 30% | `Trait STRating < 1 and Trait Selflessness = 5 and Trait Temperament = 5` |
| when offered for marriage | +1 | 5% | `Trait STRating < 1 and Trait Selflessness = 4 and Trait Temperament = 4` |
| when offered for marriage | +1 | 20% | `Trait STRating < 1 and Trait Selflessness = 5 and Trait Temperament = 5` |
| when offered for adoption | +1 | 5% | `Trait STRating < 1 and Trait Selflessness = 4 and Trait Temperament = 4` |
| when offered for adoption | +1 | 5% | `Trait STRating < 1 and Trait Selflessness = 5 and Trait Temperament = 4` |
| when offered for adoption | +1 | 30% | `Trait STRating < 1 and Trait Selflessness = 5 and Trait Temperament = 5` |
| at the end of the character's turn | +1 | 1% | `Trait Talkative >= 1 and Trait Talkative < 3` |
| at the end of the character's turn | +1 | 1% | `Trait NaturalCharisma >= 4 and Trait NaturalIntelligence < 4 and Trait Talkative < 3 and RandomPercent < 10` |
| at the end of the character's turn | +1 | 1% | `Trait Trusting >= 1` |
| at the end of the character's turn | +1 | 1% | `Trait NonAuthoritarian >= 1` |
| ending a turn in a settlement | +1 | 1% | `Trait Gregarious < 2 and RemainingMPPercentage > 80 and Trait NaturalCharisma > 3 and Trait Selflessness > 2 and Trait Temperament > 2` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
