# Traits — F

[← all traits](/Tarnholm/ris-wiki/wiki/traits) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

**75** traits whose display name begins with **F**.
[A](/Tarnholm/ris-wiki/wiki/traits-a) · [B](/Tarnholm/ris-wiki/wiki/traits-b) · [C](/Tarnholm/ris-wiki/wiki/traits-c) · [D](/Tarnholm/ris-wiki/wiki/traits-d) · [E](/Tarnholm/ris-wiki/wiki/traits-e) · **F** · [G](/Tarnholm/ris-wiki/wiki/traits-g) · [H](/Tarnholm/ris-wiki/wiki/traits-h) · [I](/Tarnholm/ris-wiki/wiki/traits-i) · [J](/Tarnholm/ris-wiki/wiki/traits-j) · [K](/Tarnholm/ris-wiki/wiki/traits-k) · [L](/Tarnholm/ris-wiki/wiki/traits-l) · [M](/Tarnholm/ris-wiki/wiki/traits-m) · [N](/Tarnholm/ris-wiki/wiki/traits-n) · [O](/Tarnholm/ris-wiki/wiki/traits-o) · [P](/Tarnholm/ris-wiki/wiki/traits-p) · [Q](/Tarnholm/ris-wiki/wiki/traits-q) · [R](/Tarnholm/ris-wiki/wiki/traits-r) · [S](/Tarnholm/ris-wiki/wiki/traits-s) · [T](/Tarnholm/ris-wiki/wiki/traits-t) · [U](/Tarnholm/ris-wiki/wiki/traits-u) · [V](/Tarnholm/ris-wiki/wiki/traits-v) · [W](/Tarnholm/ris-wiki/wiki/traits-w) · [Y](/Tarnholm/ris-wiki/wiki/traits-y) · [Z](/Tarnholm/ris-wiki/wiki/traits-z)

### Faction Heir

Appears on family members — generals, governors, leaders · pulls against [Disinherited](/Tarnholm/ris-wiki/wiki/traits-d#disinherited), [Faction Leader](/Tarnholm/ris-wiki/wiki/traits-f#faction-leader), [Leader of the Picentes](/Tarnholm/ris-wiki/wiki/traits-l#leader-of-the-picentes), [Gallaeci Chieftain](/Tarnholm/ris-wiki/wiki/traits-g#gallaeci-chieftain), [Ilergetae Chieftain](/Tarnholm/ris-wiki/wiki/traits-i#ilergetae-chieftain).

**Effects:** +1 Influence, +2 Personal Security, +10 Bribe Resistance, +4 Movement Points, +1 Hit Points

> This man is widely acknowledged as the next-in-line for the succession of authority over his people. This gives him a certain amount of power and influence regardless of his abilities.

<details>
<summary>How it is gained — 3 triggers, on becoming faction heir</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on becoming faction heir | +2 | 100% | `Trait Exheir = 1` |
| on becoming faction heir | +1 | 100% | `not FactionType carthage and not FactionType antigonid and not FactionType ptolemaic and not FactionType seleucid and not FactionType boii and not FactionType romans_julii and not FactionType roman_rebels_1 and not Facti…` |
| on becoming faction heir | +1 | 100% | `IsFactionLeader` |

</details>

---

### Faction Leader

Appears on family members — generals, governors, leaders · pulls against [Faction Heir](/Tarnholm/ris-wiki/wiki/traits-f#faction-heir), [Gallaeci Chieftain](/Tarnholm/ris-wiki/wiki/traits-g#gallaeci-chieftain), [Ilergetae Chieftain](/Tarnholm/ris-wiki/wiki/traits-i#ilergetae-chieftain), [Princeps](/Tarnholm/ris-wiki/wiki/traits-p#princeps).

**Effects:** +1 Influence, +1 Law, +1 Hit Points, +3 Personal Security, +2 Fertility, +4 Movement Points

> Being the leader of his people gives this man a certain amount of power and influence regardless of his ability. His people respect him... or at least, they pretend to.

<details>
<summary>How it is gained — 1 trigger, on becoming faction leader</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on becoming faction leader | +2 | 100% | `not FactionType carthage and not FactionType antigonid and not FactionType ptolemaic and not FactionType seleucid and not FactionType boii and not FactionType picentes and not FactionType gallaeci and not FactionType ile…` |

</details>

---

### Failed Agoge

Appears on family members — generals, governors, leaders · pulls against [Passed Agoge](/Tarnholm/ris-wiki/wiki/traits-p#passed-agoge) · never on 17 of the cultures.

**Effects:** no stat effects

> The man has completed his years of training and has failed. He has become 'Perioikoi'. This man would make a good Governor, as he can acquire the economic traits and professions that Spartiates cannot, and he can be used as a General if necessary.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Faithless

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Devout](/Tarnholm/ris-wiki/wiki/traits-d#devout), [Reverent](/Tarnholm/ris-wiki/wiki/traits-r#reverent) · cannot fall back below level 2 · never on 1 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Faithless** | 2 | +1 Unrest, -1 Influence |
| **Atheist** | 5 | +2 Unrest, -2 Influence |
| **Despises The Gods** | 12 | +3 Unrest, -3 Influence |
| **Hates The Gods** · epithet _the Faithless_ | 20 | +4 Unrest, -4 Influence |

<details>
<summary>What the game says at each level</summary>

**Faithless** — Unlike many, this man holds the rather odd opinion that he is the master of his own destiny, not the Gods.

**Atheist** — This man openly doubts the Gods as not being real, perhaps a dangerous position to adopt.

**Despises The Gods** — This man is openly scornful of religious urges in others, and priests of all kinds. Perhaps the Gods feel the same way about him.

**Hates The Gods** — This man has publicly turned his back on the Gods and all matters of religion, seeing them as a hollow sham. Some find his position extreme and worrying.


</details>

<details>
<summary>Cultures that never receive it (1)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian)

</details>

Retinue whose arrival is tied to this trait: [High Priest of Astarte](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [High Priestess of Astarte](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Manetho](/Tarnholm/ris-wiki/wiki/ancillaries-m#manetho), [Nicander](/Tarnholm/ris-wiki/wiki/ancillaries-n#nicander), [Priest of Abnoba](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Adonis](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Agin](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Aion](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Airyaman](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Ameretat](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Amon](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Anacharsis](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), and 188 more.

<details>
<summary>How it is gained — 9 triggers, when offered for adoption, when offered for marriage, on coming of age, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for adoption | +2 | 2% | always |
| when offered for adoption | +2 | 2% | always |
| when offered for marriage | +2 | 2% | always |
| when offered for marriage | +2 | 2% | always |
| on coming of age | +2 | 10% | `FatherTrait PublicAtheism >= 1` |
| on coming of age | +2 | 3% | `Trait NaturalIntelligence > 2` |
| on coming of age | +2 | 3% | `Trait NaturalIntelligence > 3` |
| on coming of age | +1 | 2% | always |
| at the end of the character's turn | +1 | 20% | `IsGeneral and FactionLeaderTrait Neglects_Artemis > 0` |

</details>

---

### Fake Omens

Appears on family members — generals, governors, leaders · pulls against [Effect Removed](/Tarnholm/ris-wiki/wiki/traits-e#effect-removed), [Bad Omen](/Tarnholm/ris-wiki/wiki/traits-b#bad-omen), [Unfavorable Omen](/Tarnholm/ris-wiki/wiki/traits-u#unfavorable-omen) · at most **2** characters may hold it.

**Effects:** +1 Troop Morale

> This General has declared that some of the recent events are actually omens sent by the gods themselves to signal good fortune for them. True or not, his troops believed it and are now ready to fight, convinced they’re on a divine mission.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 3% | `Trait NaturalIntelligence > 3 and Trait Sacred_Omens < 1 and Trait PublicFaith < 2 and Trait Pious < 2 and Trait Fake_Omens < 1 and Trait Bad_Omens < 1 and not EndedInSettlement` |
| at the end of the character's turn | +1 | 3% | `Trait NaturalIntelligence > 3 and Trait Sacred_Omens < 1 and Trait DeceiverVirtue > 0 and Trait PublicFaith < 2 and Trait Pious < 2 and Trait Fake_Omens < 1 and Trait Bad_Omens < 1 and not EndedInSettlement` |

</details>

---

### Family Defected to Carthage

Appears on family members — generals, governors, leaders · at most **3** characters may hold it · never on 14 of the cultures.

**Effects:** -1 Combat vs Carthage, -1 Influence

> Part of this man's family has defected to the Carthaginian side and now fights for them. This makes him unwilling to bear arms against the Carthaginians, with fear that he might meet his cousins. His divided loyalties also leads to others doubting his true allegiance.

<details>
<summary>Cultures that never receive it (14)</summary>

[Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait WifeFamilyWealth > 1 and Trait Family_Defected < 1 and ( CultureType iberian or CultureType celtiberian or CultureType libyan ) and I_SettlementOwner Carthage = carthage and DiplomaticStanceFromCharacter carthage =…` |

</details>

---

### Family Ties with Carthage

Appears on family members — generals, governors, leaders · at most **5** characters may hold it · never on 14 of the cultures.

**Effects:** -1 Combat vs Carthage, +1 Influence

> This man's sister was given in marriage to a Carthaginian general, along with promises of a better future and sacred libations. Regardless of his feelings about it, due to the political alliance between the two families, he is not interested in leading military campaigns against the Carthaginians. Instead, he seeks the intermediation of his sister and the political support of his brother-in-law, to gain legitimacy and power among his people.

<details>
<summary>Cultures that never receive it (14)</summary>

[Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 8 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 2% | `Trait Xenophilia > 0 and Trait Family_Ties_Carthage < 1 and ( CultureType iberian or CultureType celtiberian or CultureType libyan ) and I_SettlementOwner Carthage = carthage and not DiplomaticStanceFromCharacter carthag…` |
| at the end of the character's turn | +1 | 2% | `Trait WifeFamilyWealth > 3 and Trait Family_Ties_Carthage < 1 and ( CultureType iberian or CultureType celtiberian or CultureType libyan ) and I_SettlementOwner Carthage = carthage and not DiplomaticStanceFromCharacter c…` |
| at the end of the character's turn | +1 | 2% | `Trait Xenophilia > 0 and Trait Family_Ties_Carthage < 1 and ( CultureType iberian or CultureType celtiberian or CultureType libyan ) and I_SettlementOwner Carthage = carthage and DiplomaticStanceFromCharacter carthage = …` |
| at the end of the character's turn | +1 | 2% | `Trait WifeFamilyWealth > 3 and Trait Family_Ties_Carthage < 1 and ( CultureType iberian or CultureType celtiberian or CultureType libyan ) and I_SettlementOwner Carthage = carthage and DiplomaticStanceFromCharacter carth…` |
| at the end of the character's turn | +1 | 2% | `FactionType syracuse and Trait Family_Ties_Carthage < 1 and Trait Xenophilia > 0 and I_SettlementOwner Carthage = carthage and DiplomaticStanceFromCharacter carthage = Allied` |
| at the end of the character's turn | +1 | 2% | `FactionType syracuse and Trait Family_Ties_Carthage < 1 and Trait WifeFamilyWealth > 3 and I_SettlementOwner Carthage = carthage and DiplomaticStanceFromCharacter carthage = Allied` |
| at the end of the character's turn | +1 | 2% | `FactionType sardinians and Trait Family_Ties_Carthage < 1 and Trait Xenophilia > 0 and I_SettlementOwner Carthage = carthage and DiplomaticStanceFromCharacter carthage = Allied` |
| at the end of the character's turn | +1 | 2% | `FactionType sardinians and Trait Family_Ties_Carthage < 1 and Trait WifeFamilyWealth > 3 and I_SettlementOwner Carthage = carthage and DiplomaticStanceFromCharacter carthage = Allied` |

</details>

---

### Family Ties with Syracuse

Appears on family members — generals, governors, leaders · at most **2** characters may hold it · never on 14 of the cultures.

**Effects:** +1 Combat vs Syracuse

> This man's family has long-standing ties to the ruling elite of Syracuse. Even though his loyalty to Carthage may occasionally be called into question, we might one day benefit from his associations with Syracusan citizens and their understanding of the city's defences.

<details>
<summary>Cultures that never receive it (14)</summary>

[Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 2 triggers, when offered for marriage, when offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 10% | `FactionType carthage and Trait Family_Ties_Syracuse < 1 and I_SettlementOwner Syracuse = syracuse` |
| when offered for adoption | +1 | 10% | `FactionType carthage and Trait Family_Ties_Syracuse < 1 and I_SettlementOwner Syracuse = syracuse` |

</details>

---

### Far from the Capital

Appears on family members — generals, governors, leaders · **2** levels · never on 12 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Far from the Capital** | 2 | -2 Movement Points |
| **Forgotten Administrator** | 6 | -4 Movement Points, -1 Influence, -1 Command, -1 Management |

<details>
<summary>What the game says at each level</summary>

**Far from the Capital** — This man was sent to a distant province not by choice but by necessity, and it shows. Though effective, his heart is not in it, and he longs for the streets of the capital, spending his days staring into the horizon, wondering if his people still remember him. He is increasingly homesick and will find some other ways to entertain himself.

**Forgotten Administrator** — Once a rising star in politics, now a dusty footnote in a distant province, this man contemplates the cruel hand of fate. His ambition is fading the longer he is from his homeland, but his growing familiarity with the locals means he’s considering a second career as a local wine taster.


</details>

<details>
<summary>Cultures that never receive it (12)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 6 triggers, at the end of the character's turn, ending a turn in a settlement (2 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait LoyaltyLevel < 7 and DistanceCapital > 160 and not IsFactionLeader and not IsFactionHeir and Trait Bored < 2 and NoActionThisTurn and Trait Energetic > 1 and CharacterIsLocal and Trait Humble < 1 and RandomPercent …` |
| at the end of the character's turn | +1 | 1% | `Trait LoyaltyLevel < 7 and DistanceCapital > 160 and not IsFactionLeader and not IsFactionHeir and Trait Bored < 2 and NoActionThisTurn and Trait NaturalEnergy > 2 and CharacterIsLocal and Trait Selflessness < 5 and Rand…` |
| ending a turn in a settlement | +1 | 1% | `Trait LoyaltyLevel < 7 and DistanceCapital > 160 and not IsFactionLeader and not IsFactionHeir and Trait Bored < 2 and Trait Energetic > 1 and CharacterIsLocal and Trait Selflessness < 5 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Trait LoyaltyLevel < 7 and DistanceCapital > 160 and not IsFactionLeader and not IsFactionHeir and Trait Bored < 2 and Trait NaturalEnergy > 2 and CharacterIsLocal and Trait Selflessness < 5 and RandomPercent < 10` |
| at the end of the character's turn | loses2 | 100% | `Trait Bored = 1 and DistanceCapital < 150` |
| at the end of the character's turn | loses6 | 100% | `Trait Bored = 2 and DistanceCapital < 150` |

</details>

---

### Father Conquered Carthage

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence

> To be the son of the man who conquered Carthage is to inherit not just a name but a legacy of victory. Soldiers who served under his father stand straighter in his presence. Nobles who witnessed or heard of that great victory treat his words with a respect that would take others years to achieve. Whether he will prove worthy of his father feats remains to be seen.

<details>
<summary>How it is gained — 2 triggers, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FatherTrait Carthage_Conquered = 1 and Trait Carthage_Conqueror_Son < 1` |
| on coming of age | +1 | 100% | `FatherTrait Carthage_Captured = 1 and Trait Carthage_Conqueror_Son < 1` |

</details>

---

### Father Conquered Messana

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence · grants the epithet _Messalla_

> To be the son of the man who conquered Messana and established the Roman armies out of Sicily for the first time in history is to inherit not just a name but a legacy of victory. Soldiers who served under his father recognize him and want to be in his presence. Senators who witnessed or heard of that great victory treat his words with a respect that would take others years to achieve.

<details>
<summary>How it is gained — 1 trigger, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FatherTrait Messana_Captured_R = 1 and Trait Messana_Conqueror_Son < 1` |

</details>

---

### Father Conquered Rome

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence

> To be the son of the man who conquered Rome is to inherit not just a name but a legacy of victory. Soldiers who served under his father stand straighter in his presence. Nobles who witnessed or heard of the fall of Rome treat his words with a respect that would take others years to achieve. Whether he will prove worthy of his father feats remains to be seen.

<details>
<summary>How it is gained — 2 triggers, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FatherTrait Rome_Captured_Civ = 1 and Trait Rome_Conqueror_Son < 1` |
| on coming of age | +1 | 100% | `FatherTrait CarthageCapturedRoma = 1 and Trait Rome_Conqueror_Son < 1` |

</details>

---

### Father Conquered Syrakousai

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence

> To be the son of the man who conquered Syrakousai is to inherit not just a name but a legacy of victory. Soldiers who served under his father stand straighter in his presence. Nobles who witnessed or heard of the fall of Syrakousai treat his words with a respect that would take others years to achieve. Whether he will prove worthy of his father feats remains to be seen.

<details>
<summary>How it is gained — 3 triggers, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FatherTrait Syracuse_Captured = 1 and Trait Syracuse_Conqueror_Son < 1` |
| on coming of age | +1 | 100% | `FatherTrait SyracuseConqueror = 1 and Trait Syracuse_Conqueror_Son < 1` |
| on coming of age | +1 | 100% | `FatherTrait RomanConquerorSyracuse = 2 and Trait Syracuse_Conqueror_Son < 1` |

</details>

---

### Father Desecrated Delphoi

Appears on family members — generals, governors, leaders.

**Effects:** -1 Influence

> To be the son of the man who desecrated Delphoi is to inherit a legacy of shame and dishonor. A reminder that unthinkable acts have consequences long after a man becomes dust.

<details>
<summary>How it is gained — 1 trigger, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FatherTrait Delphoi_Destroyer = 1 and Trait Delphoi_Destroyer_Son < 1` |

</details>

---

### Favour of the Gods

Appears on family members — generals, governors, leaders · **3** levels · pulls against Sane, [Irreverent](/Tarnholm/ris-wiki/wiki/traits-i#irreverent) · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Favour of the Gods** | 1 | +1 Influence, -1 Personal Security |
| **Love of the Gods** | 2 | +2 Influence, -2 Personal Security, +1 Troop Morale |
| **One of the Gods** | 4 | -1 Influence, -3 Personal Security, +2 Troop Morale |

<details>
<summary>What the game says at each level</summary>

**Favour of the Gods** — This man has the favour of the Gods. They watch over his every move, shielding him from harm. Oh yes, they do this. His soldiers march with confidence, knowing the gods seem to have a soft spot for their commander.

**Love of the Gods** — The Gods love this man, and provide for his every wish. They do so subtly, however, through unwitting mortals, mortals who had better mind their manners… Such perceived divine patronage grants him tremendous influence, as few dare oppose one whom the gods themselves appear to champion.

**One of the Gods** — This man has become convinced of his own divinity, demanding the worship and absolute obedience required of a god. His belief in his divine nature manifests in increasingly tyrannical behaviour, as he views any opposition as blasphemy deserving of death.


</details>

Retinue whose arrival is tied to this trait: [Fanatic](/Tarnholm/ris-wiki/wiki/ancillaries-f#fanatic), [Oracle](/Tarnholm/ris-wiki/wiki/ancillaries-o#oracle), [Priest of Neptune](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Pandaros](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Yamm](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Prophet](/Tarnholm/ris-wiki/wiki/ancillaries-p#prophet), [Prophet](/Tarnholm/ris-wiki/wiki/ancillaries-p#prophet-prophet-carthage1), [Sacred Snake](/Tarnholm/ris-wiki/wiki/ancillaries-s#sacred-snake), [Spear of Achilles](/Tarnholm/ris-wiki/wiki/ancillaries-s#spear-of-achilles), [Zealot](/Tarnholm/ris-wiki/wiki/ancillaries-z#zealot).

<details>
<summary>How it is gained — 3 triggers, on coming of age, character damaged by disaster, on surviving an assassination attempt</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 5% | `CultureType carthaginian` |
| character damaged by disaster | +1 | 60% | `RandomPercent < 5` |
| on surviving an assassination attempt | +1 | 2% | always |

</details>

---

### Favoured by the Faction in Power

Appears on family members — generals, governors, leaders · pulls against [Leading Noble](/Tarnholm/ris-wiki/wiki/traits-l#leading-noble), [Aligned with Gisqo](/Tarnholm/ris-wiki/wiki/traits-a#aligned-with-gisqo), [Gisqo Favour](/Tarnholm/ris-wiki/wiki/traits-g#gisqo-favour), [Opposes Magonnid Rule](/Tarnholm/ris-wiki/wiki/traits-o#opposes-magonnid-rule), [Aligned with Magonnids](/Tarnholm/ris-wiki/wiki/traits-a#aligned-with-magonnids), [Magonnid Favour](/Tarnholm/ris-wiki/wiki/traits-m#magonnid-favour), [Opposes Faction in Power](/Tarnholm/ris-wiki/wiki/traits-o#opposes-faction-in-power), [Aligned with Neutral Faction](/Tarnholm/ris-wiki/wiki/traits-a#aligned-with-neutral-faction), [Opposes Gisqon Rule](/Tarnholm/ris-wiki/wiki/traits-o#opposes-gisqon-rule), [Opposes Barcid Rule](/Tarnholm/ris-wiki/wiki/traits-o#opposes-barcid-rule), [Allied with the Barcids](/Tarnholm/ris-wiki/wiki/traits-a#allied-with-the-barcids), [Barcid Favour](/Tarnholm/ris-wiki/wiki/traits-b#barcid-favour), [Opposes Hannonid Rule](/Tarnholm/ris-wiki/wiki/traits-o#opposes-hannonid-rule), [Aligned with Hannonids](/Tarnholm/ris-wiki/wiki/traits-a#aligned-with-hannonids), [Hannonid Favour](/Tarnholm/ris-wiki/wiki/traits-h#hannonid-favour).

**Effects:** +1 Influence

> A neutral but independent faction, outside the scope of the usual main parties, dominates the politics at the Carthaginian senate and as one of the members of this political group, this man career profits from that reality, enjoying a good amount of stability and opportunities for his career development that his rivals won't certainly have.

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 100% | `IsGeneral and FactionType carthage and not IsFactionLeader and FactionLeaderTrait Neutral = 1 and Trait Giscon < 1 and Trait Neutral = 1 and Trait NeutralLeader < 1 and Trait Magonnid < 1` |

</details>

---

### Favours Expansion in Africa

Appears on family members — generals, governors, leaders · pulls against [Favours Expansion in Ispanya](/Tarnholm/ris-wiki/wiki/traits-f#favours-expansion-in-ispanya), [Favours Expansion in Sikelia](/Tarnholm/ris-wiki/wiki/traits-f#favours-expansion-in-sikelia), [Favours Expansion in Italy](/Tarnholm/ris-wiki/wiki/traits-f#favours-expansion-in-italy) · at most **20** characters may hold it.

**Effects:** +1 Combat vs Libyan, -1 Combat vs Roman, -1 Combat vs Greek

> Favouring expansion in Africa over distant lands, this man aligns with the elders and generals who share this vision. He dreams of conquering it and using its riches to make Carthage's the most powerful city in the world. To achieve this, he is actively supporting the Republic's pursuit of this goal while showing disfavour towards risky military campaigns in other regions.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `FactionType carthage and Trait Favours_African_Expansion < 1 and Trait Favours_Iberian_Expansion < 1 and Trait Favours_Sicilian_Expansion < 1 and Trait Favours_Italian_Expansion < 1 and Trait Carthaginian_Aristocrat = 1 …` |
| at the end of the character's turn | +1 | 2% | `FactionType carthage and Trait Favours_African_Expansion < 1 and Trait Favours_Iberian_Expansion < 1 and Trait Favours_Sicilian_Expansion < 1 and Trait Favours_Italian_Expansion < 1 and Trait Carthaginian_Aristocrat = 1 …` |

</details>

---

### Favours Expansion in Ispanya

Appears on family members — generals, governors, leaders · pulls against [Favours Expansion in Sikelia](/Tarnholm/ris-wiki/wiki/traits-f#favours-expansion-in-sikelia), [Favours Expansion in Africa](/Tarnholm/ris-wiki/wiki/traits-f#favours-expansion-in-africa), [Favours Expansion in Italy](/Tarnholm/ris-wiki/wiki/traits-f#favours-expansion-in-italy) · at most **20** characters may hold it.

**Effects:** +1 Combat vs Gallic, +1 Combat vs Celtiberian, -1 Combat vs Greek

> Favouring expansion in Ispanya, this man stands with the elders and generals who share this vision. He is determined that Ispanya is the future, and he heard about it being rich in horses, men and silver. Regardless of the reasons, he is actively promoting the Republic's efforts in this region while showing reluctance towards military campaigns elsewhere.

<details>
<summary>How it is gained — 3 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `FactionType carthage and Trait Favours_African_Expansion < 1 and Trait Favours_Iberian_Expansion < 1 and Trait Favours_Sicilian_Expansion < 1 and Trait Favours_Italian_Expansion < 1 and Trait Carthaginian_Aristocrat = 1 …` |
| at the end of the character's turn | +1 | 1% | `FactionType carthage and Trait Favours_African_Expansion < 1 and Trait Favours_Iberian_Expansion < 1 and Trait Favours_Sicilian_Expansion < 1 and Trait Favours_Italian_Expansion < 1 and Trait Carthaginian_Aristocrat = 1 …` |
| at the end of the character's turn | +1 | 1% | `FactionType carthage and Trait Favours_African_Expansion < 1 and Trait Favours_Iberian_Expansion < 1 and Trait Favours_Sicilian_Expansion < 1 and Trait Favours_Italian_Expansion < 1 and Trait Carthaginian_Aristocrat = 1 …` |

</details>

---

### Favours Expansion in Italy

Appears on family members — generals, governors, leaders · pulls against [Favours Expansion in Ispanya](/Tarnholm/ris-wiki/wiki/traits-f#favours-expansion-in-ispanya), [Favours Expansion in Sikelia](/Tarnholm/ris-wiki/wiki/traits-f#favours-expansion-in-sikelia), [Favours Expansion in Africa](/Tarnholm/ris-wiki/wiki/traits-f#favours-expansion-in-africa) · at most **20** characters may hold it.

**Effects:** +1 Combat vs Roman, -1 Combat vs Greek

> Favouring expansion in Italy to counter Rome's growing influence, this man supports the elders and generals who share this vision, actively furthering the Republic's goals in this region while showing reluctance towards military campaigns elsewhere.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `FactionType carthage and Trait Favours_African_Expansion < 1 and Trait Favours_Iberian_Expansion < 1 and Trait Favours_Sicilian_Expansion < 1 and Trait Favours_Italian_Expansion < 1 and Trait Carthaginian_Aristocrat = 1 …` |
| at the end of the character's turn | +1 | 1% | `FactionType carthage and Trait Favours_African_Expansion < 1 and Trait Favours_Iberian_Expansion < 1 and Trait Favours_Sicilian_Expansion < 1 and Trait Favours_Italian_Expansion < 1 and Trait Carthaginian_Aristocrat = 1 …` |

</details>

---

### Favours Expansion in Sikelia

Appears on family members — generals, governors, leaders · pulls against [Favours Expansion in Ispanya](/Tarnholm/ris-wiki/wiki/traits-f#favours-expansion-in-ispanya), [Favours Expansion in Africa](/Tarnholm/ris-wiki/wiki/traits-f#favours-expansion-in-africa), [Favours Expansion in Italy](/Tarnholm/ris-wiki/wiki/traits-f#favours-expansion-in-italy) · at most **20** characters may hold it.

**Effects:** +1 Combat vs Greek, -1 Combat vs Gallic, -1 Combat vs Celtiberian

> By endorsing expansion in Sikelia, historically full of with Carthaginian setbacks, this man aligns with the elders and generals that have the same objective, actively advancing the Republic's interests in this area while showing reluctance towards military campaigns elsewhere.

<details>
<summary>How it is gained — 3 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `FactionType carthage and Trait Favours_African_Expansion < 1 and Trait Favours_Iberian_Expansion < 1 and Trait Favours_Sicilian_Expansion < 1 and Trait Favours_Italian_Expansion < 1 and Trait Carthaginian_Aristocrat = 1 …` |
| at the end of the character's turn | +1 | 1% | `FactionType carthage and Trait Favours_African_Expansion < 1 and Trait Favours_Iberian_Expansion < 1 and Trait Favours_Sicilian_Expansion < 1 and Trait Favours_Italian_Expansion < 1 and Trait Carthaginian_Aristocrat = 1 …` |
| at the end of the character's turn | +1 | 2% | `FactionType carthage and Trait Favours_African_Expansion < 1 and Trait Favours_Iberian_Expansion < 1 and Trait Favours_Sicilian_Expansion < 1 and Trait Favours_Italian_Expansion < 1 and Trait Carthaginian_Aristocrat = 1 …` |

</details>

---

### Feast Lover

Appears on family members — generals, governors, leaders · pulls against [Frugal](/Tarnholm/ris-wiki/wiki/traits-f#frugal), [Picky Eater](/Tarnholm/ris-wiki/wiki/traits-p#picky-eater), [Lover of Feasts](/Tarnholm/ris-wiki/wiki/traits-l#lover-of-feasts), [Stern](/Tarnholm/ris-wiki/wiki/traits-s#stern) · at most **1** character may hold it.

**Effects:** +1 Influence, -1 Unrest, +1 Management

> This Makedonian general is famous for his feasts, where the wine flows freely and the food never stops. A good general must not be afraid to drink freely after a victory, or loss, or draw.

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `Trait Sobriety < 1 and Trait Epicurean > 0 and Trait Temperament > 3 and Trait Gluttonous_General < 1 and FactionType antigonid and Trait Austere < 1 and Trait Stoic < 1 and Trait Wealthy > 1 and Attribute Influence < 6` |
| ending a turn in a settlement | +1 | 1% | `Trait Sobriety < 1 and Trait Drink > 1 and Trait Temperament > 3 and Trait Gluttonous_General < 1 and FactionType antigonid and Trait Austere < 1 and Trait Stoic < 1 and Trait Wealthy > 1 and Attribute Influence < 6` |

</details>

---

### Feeling Poorly

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Healthy](/Tarnholm/ris-wiki/wiki/traits-h#healthy) · cannot fall back below level 3.

| Level | At points | Effects |
|---|---:|---|
| **Feeling Poorly** | 2 | -1 Command, -1 Hit Points |
| **Given to Ill-Health** | 3 | -2 Command, -2 Hit Points, -1 Influence, -1 Management |
| **Hypochondriac** | 5 | -3 Command, -3 Hit Points, -2 Influence, -2 Management |

<details>
<summary>What the game says at each level</summary>

**Feeling Poorly** — At times, this man finds himself indisposed to matters of politics or war. Despite his devotion to bizarre cures and overpriced elixirs, good health remains as elusive as an escaped slave.

**Given to Ill-Health** — It is common to find this man sick in bed. From mysterious fevers to suspicious coughs, he has had them all, and somehow, none have managed to finish the job. Many whisper about his condition as a weak and frail person...

**Hypochondriac** — Pain is a constant companion to this man, with him barely moving from his bed, moaning. Disease stalks him at every moment, waiting for a chance to bring further misery, or the release of death. No one believes he can govern a city or lead an army...


</details>

Retinue whose arrival is tied to this trait: [Druidic Doctor](/Tarnholm/ris-wiki/wiki/ancillaries-d#druidic-doctor), [Healer](/Tarnholm/ris-wiki/wiki/ancillaries-h#healer), [Herbalist](/Tarnholm/ris-wiki/wiki/ancillaries-h#herbalist-herbalist), [Illyrian Herbalist](/Tarnholm/ris-wiki/wiki/ancillaries-i#illyrian-herbalist), [Leech](/Tarnholm/ris-wiki/wiki/ancillaries-l#leech), [Leech](/Tarnholm/ris-wiki/wiki/ancillaries-l#leech-leech2), [Physician](/Tarnholm/ris-wiki/wiki/ancillaries-p#physician).

<details>
<summary>How it is gained — 11 triggers, on coming of age, when offered for marriage, lesser general offered for adoption, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +2 | 1% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for marriage | +2 | 1% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +2 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +2 | 6% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +2 | 1% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| ending a turn in a settlement | +1 | 1% | `RemainingMPPercentage = 100 and SettlementBuildingExists >= hospital_2 and Trait Hypochondriac > 0 and Trait Hypochondriac < 3` |
| on coming of age | +2 | 2% | always |
| on coming of age | +2 | 1% | `Trait NaturalEnergy < 3` |
| at the end of the character's turn | +1 | 1% | `Trait NaturalEnergy < 3 and Trait Temperament < 4 and Trait Hypochondriac < 3 and RandomPercent < 40` |
| on coming of age | +2 | 10% | `FatherTrait UglyWife > 0 and Trait NaturalEnergy < 5` |
| at the end of the character's turn | +1 | 5% | `Trait TurnsAlive > 5 and RandomPercent < 20` |

</details>

---

### Feeling Thirsty

Appears on family members — generals, governors, leaders · **2** levels · pulls against [Enemy Camp Captured](/Tarnholm/ris-wiki/wiki/traits-e#enemy-camp-captured-enemycampcaptured), [Enemy Camp Captured](/Tarnholm/ris-wiki/wiki/traits-e#enemy-camp-captured), [Effect Removed](/Tarnholm/ris-wiki/wiki/traits-e#effect-removed-remove-thirst) · at most **2** characters may hold it · cannot fall back below level 3.

| Level | At points | Effects |
|---|---:|---|
| **Feeling Thirsty** | 1 | -1 Troop Morale |
| **Desperately Thirsty** | 2 | -2 Troop Morale, -1 Hit Points, -4 Battle Surgery |

<details>
<summary>What the game says at each level</summary>

**Feeling Thirsty** — The well has run dry, and so has the patience of the men. The general is now issuing orders with cracked lips, and the soldiers have taken to licking the morning dew off their shields. \nThis can happen when a settlement is besieged and runs out of water. It might get better with rain, or, more likely, when the enemy decides they’ve had enough fun with the siege.

**Desperately Thirsty** — The situation is dire. The cisterns have long run dry, and the men’s tongues are as dry as a desert. If the siege isn’t lifted soon, there may not be a single soldier left alive. \nThis occurs when a settlement is besieged and there’s absolutely no water left. Rescue, rain, or ruin await.


</details>

<details>
<summary>How it is gained — 3 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 10% | `Trait LogisticalSkill < 3 and Trait Thirsty < 2 and IsUnderSiege and HasResource aor_numidian and CharacterIsLocal and Trait Winter_Campaigning < 1 and not CultureType arab and not CultureType libyan and Trait Supplies <…` |
| ending a turn in a settlement | +1 | 10% | `Trait LogisticalSkill < 3 and Trait Thirsty < 2 and IsUnderSiege and HasResource aor_arab and CharacterIsLocal and not CultureType ethiopian and not CultureType arab and Trait Winter_Campaigning < 1 and Trait Supplies < …` |
| ending a turn in a settlement | +1 | 10% | `Trait LogisticalSkill < 3 and Trait Thirsty < 2 and IsUnderSiege and HasResource aor_ethiopian and CharacterIsLocal and not CultureType ethiopian and not CultureType arab and Trait Winter_Campaigning < 1 and Trait Suppli…` |

</details>

---

### Feels Neglected

Appears on family members — generals, governors, leaders · pulls against [Fortune Seeker](/Tarnholm/ris-wiki/wiki/traits-f#fortune-seeker), [Protector of the Frontier](/Tarnholm/ris-wiki/wiki/traits-p#protector-of-the-frontier), [Frontier Dweller](/Tarnholm/ris-wiki/wiki/traits-f#frontier-dweller), [Hero of the Frontier](/Tarnholm/ris-wiki/wiki/traits-h#hero-of-the-frontier) · at most **4** characters may hold it · never on 10 of the cultures.

**Effects:** -1 Influence

> The further this man gets from the heart of the capital, the more disconnected he feels, increasingly believing that he has been forgotten by those in power. His ambition is slowly eroding as the years pass without recognition, making him question his own duty.

<details>
<summary>Cultures that never receive it (10)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `Trait LoyaltyLevel < 6 and DistanceCapital > 160 and not IsFactionLeader and not IsFactionHeir and Trait Feels_Negleted < 1 and Trait Slothful_Governor < 1 and Trait Selflessness < 4 and Attribute Influence >= 5 and Rand…` |
| ending a turn in a settlement | loses1 | 100% | `Trait Feels_Negleted > 0 and DistanceCapital < 150 and not IsFactionLeader and not IsFactionHeir` |

</details>

---

### Filthy Minded

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Firm Personal Morality](/Tarnholm/ris-wiki/wiki/traits-f#firm-personal-morality) · cannot fall back below level 3.

| Level | At points | Effects |
|---|---:|---|
| **Filthy Minded** | 1 | -1 Influence, -2 Bribe Resistance |
| **Licentious** | 4 | -2 Influence, -3 Bribe Resistance |
| **Lewd** · epithet _the Lewd_ | 6 | -3 Influence, -5 Bribe Resistance |

<details>
<summary>What the game says at each level</summary>

**Filthy Minded** — This man has a leering manner which does little to disguise the prurient turn of his mind.

**Licentious** — This man's smutty inclinations lead him to take liberties that others would think twice about.

**Lewd** — This man has no restraint in his lewd and lascivious language and behaviour, and delights in his collection of 'unusual' artworks… Local sculptors now charge extra to chisel statues for his garden, citing "emotional distress."


</details>

Retinue whose arrival is tied to this trait: [Bandit](/Tarnholm/ris-wiki/wiki/ancillaries-b#bandit), [Sosibius](/Tarnholm/ris-wiki/wiki/ancillaries-s#sosibius).

<details>
<summary>How it is gained — 6 triggers, on coming of age, senate exposure, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 10% | `FatherTrait Prim >= 1` |
| on coming of age | +1 | 2% | always |
| senate exposure | +3 | 20% | always |
| at the end of the character's turn | +1 | 1% | `Trait Lewd >= 1` |
| at the end of the character's turn | +1 | 1% | `Trait Perverted < 6 and Trait Prim < 1 and Trait Upright < 1 and Trait Selflessness < 5 and RandomPercent < 10` |
| at the end of the character's turn | +1 | 1% | `Trait TurnsAlive > 5 and RandomPercent < 20` |

</details>

---

### Financially Irregular

Appears on family members — generals, governors, leaders · **5** levels · pulls against [Trustworthy](/Tarnholm/ris-wiki/wiki/traits-t#trustworthy), [Stern](/Tarnholm/ris-wiki/wiki/traits-s#stern) · cannot fall back below level 6 · never on 1 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Financially Irregular** | 1 | -1 Management, -5 Tax Collection |
| **Fiscally Flexible** | 4 | -1 Management, -10 Tax Collection |
| **Embezzler** | 8 | -2 Management, -15 Tax Collection |
| **Notorious Embezzler** | 14 | -3 Management, -1 Influence, -20 Tax Collection |
| **Infamous Embezzler** | 20 | -3 Management, -2 Influence, -30 Tax Collection |

<details>
<summary>What the game says at each level</summary>

**Financially Irregular** — This man's financial dealings are surrounded by suspicion, and when cash flows through his hands, some sticks to his fingers and never appears again.

**Fiscally Flexible** — This man has a flexible attitude towards the issue of ownership, especially where money is concerned.

**Embezzler** — The exorbitant wealth of your people has had 'unintended side effects' on your ruling class, causing a large boom of selfish and greedy men who seek to enrich themselves with funds that should rightly belong to the treasury.

**Notorious Embezzler** — Infamous for misappropriating public funds, this man's reputation as an embezzler precedes him, relegating him to governance in the most remote poor regions.

**Infamous Embezzler** — This man's financial dealings are always surrounded by suspicion, and when cash goes anywhere near him, very little of it ever reaches the proper treasury.


</details>

<details>
<summary>Cultures that never receive it (1)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian)

</details>

Retinue whose arrival is tied to this trait: [Treasurer](/Tarnholm/ris-wiki/wiki/ancillaries-t#treasurer).

<details>
<summary>How it is gained — 19 triggers, ending a turn in a settlement, on coming of age, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `RemainingMPPercentage = 100 and SettlementBuildingExists >= forum and RandomPercent < 20` |
| on coming of age | +1 | 2% | `Trait Selflessness < 2` |
| on coming of age | +1 | 2% | `Trait Selflessness < 4` |
| ending a turn in a settlement | +1 | 1% | `CharacterIsLocal and SettlementOrderLevel law <= 4 and RandomPercent < 11` |
| ending a turn in a settlement | +1 | 1% | `Trait LoyaltyLevel < 6 and DistanceCapital > 160 and not IsFactionLeader and not IsFactionHeir and Trait Humble < 1 and Trait Bored > 1 and CharacterIsLocal and RandomPercent < 30` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 105000 and Trait Austere < 1 and Trait Upright < 2 and Trait Just < 2 and Trait Selflessness < 5 and Attribute Management < 6 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 150000 and Trait Austere < 2 and Trait Upright < 2 and Trait Just < 2 and Trait Selflessness < 5 and Attribute Management < 6 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 200000 and Trait Austere < 3 and Trait Upright < 3 and Attribute Management < 8 and Trait Selflessness < 5 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 200000 and Trait Austere < 3 and Trait Upright < 3 and Attribute Management < 8 and Trait Selflessness < 5 and Trait Duty > 1 and RandomPercent < 5 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 100000 and GovernorTaxLevel > tax_high and RandomPercent < 5 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 1% | `Trait Favoritism > 0 and RandomPercent < 5 and Trait Duty < 1 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 1% | `Trait Cronyism > 0 and RandomPercent < 5 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 1% | `Trait Nepotism > 0 and RandomPercent < 5 and CharacterIsLocal` |
| at the end of the character's turn | +1 | 1% | `Trait Selflessness < 4 and RandomPercent < 10` |
| at the end of the character's turn | +1 | 5% | `Trait Selflessness < 4 and RandomPercent < 10 and Trait Indebted > 1` |
| at the end of the character's turn | +1 | 5% | `Trait Selflessness < 5 and RandomPercent < 10 and Trait Indebted_Barbarian > 1 and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic or CultureType celtiberian )` |
| ending a turn in a settlement | +1 | 1% | `RemainingMPPercentage > 85 and Trait Ignorance < 1 and Trait Selflessness < 4 and Trait Duty > 1 and Trait AttunedGovernor > 0 and Attribute Influence > 5 and Trait NaturalIntelligence > 2 and Trait NaturalEnergy > 3 and…` |
| at the end of the character's turn | +1 | 10% | `Trait SpoilsCorrupt > 0` |
| ending a turn in a settlement | +1 | 1% | `Trait Mercenary_Connections > 2 and Trait Indebted < 4 and not CultureType barbarian and not CultureType dacian and not CultureType brittonic and not CultureType germanic and not CultureType celtiberian and RandomPercent…` |

</details>

---

### Firm Personal Morality

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Filthy Minded](/Tarnholm/ris-wiki/wiki/traits-f#filthy-minded), [Strong Language](/Tarnholm/ris-wiki/wiki/traits-s#strong-language), [Immoral](/Tarnholm/ris-wiki/wiki/traits-i#immoral), [Scandalous Favoritism](/Tarnholm/ris-wiki/wiki/traits-s#scandalous-favoritism), [Surrounded by His Inner Circle](/Tarnholm/ris-wiki/wiki/traits-s#surrounded-by-his-inner-circle), [Notorious Nepotist](/Tarnholm/ris-wiki/wiki/traits-n#notorious-nepotist), [Abusive Tendencies](/Tarnholm/ris-wiki/wiki/traits-a#abusive-tendencies) · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Firm Personal Morality** | 1 | +1 Law |
| **Prim** | 4 | -1 Influence, +2 Law |
| **Prim and Proper** | 8 | -2 Influence, -1 Squalor, +3 Law |

<details>
<summary>What the game says at each level</summary>

**Firm Personal Morality** — This man behaves at all times in a correct fashion, and insists on doing what is right rather than what is convenient.

**Prim** — Correctness in all things make this man a little humourless. His high standards are almost impossible to meet.

**Prim and Proper** — Nothing is quite good enough for this man, added to which nothing is ever quite clean or morally pure enough either. Many people find him to be an utter pain.


</details>

Retinue whose arrival is tied to this trait: [Aristarchus of Samoodrysians](/Tarnholm/ris-wiki/wiki/ancillaries-a#aristarchus-of-samoodrysians), [Aristophanes](/Tarnholm/ris-wiki/wiki/ancillaries-a#aristophanes), [Crates of Mallus](/Tarnholm/ris-wiki/wiki/ancillaries-c#crates-of-mallus), [Fabius Pictor](/Tarnholm/ris-wiki/wiki/ancillaries-f#fabius-pictor), [Librarian](/Tarnholm/ris-wiki/wiki/ancillaries-l#librarian), [Urban Planner](/Tarnholm/ris-wiki/wiki/ancillaries-u#urban-planner), [Zenodotus](/Tarnholm/ris-wiki/wiki/ancillaries-z#zenodotus).

<details>
<summary>How it is gained — 31 triggers, on coming of age, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 10% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| on coming of age | +1 | 1% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for marriage | +1 | 10% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for marriage | +1 | 10% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for marriage | +1 | 3% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for adoption | +1 | 10% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for adoption | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| lesser general offered for adoption | +1 | 10% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for marriage | +1 | 2% | always |
| when offered for adoption | +1 | 2% | always |
| lesser general offered for adoption | +1 | 2% | always |
| on coming of age | +1 | 20% | `FatherTrait Cuckold >= 1` |
| on coming of age | +1 | 20% | `FatherTrait Prim >= 1` |
| on coming of age | +1 | 5% | always |
| at the end of the character's turn | +1 | 1% | `IsGeneral and Trait Selflessness < 4 and Trait NaturalIntelligence > 3 and Trait NaturalEnergy > 3 and Trait NaturalCharisma > 3 and Trait Temperament < 4 and RandomPercent < 15` |
| on marriage | +1 | 40% | `Trait Girls >= 1` |
| on marriage | +3 | 60% | `Trait Girls >= 2` |
| on marriage | +6 | 40% | `Trait Girls >= 3` |
| on marriage | +12 | 25% | `Trait Girls >= 4` |
| on marriage | +1 | 10% | always |
| on becoming a father | +1 | 40% | `Trait Girls >= 1` |
| on becoming a father | +3 | 60% | `Trait Girls >= 2` |
| on becoming a father | +6 | 40% | `Trait Girls >= 3` |
| on becoming a father | +12 | 25% | `Trait Girls >= 4` |
| on becoming a father | +1 | 5% | always |
| at the end of the character's turn | +1 | 1% | `Trait NonAuthoritarian >= 1` |
| at the end of the character's turn | +1 | 1% | `Trait Prim >= 1` |
| at the end of the character's turn | +1 | 5% | `Trait SpoilsPopular > 0` |
| at the end of the character's turn | +1 | 5% | `Trait SpoilsChampion > 0` |
| at the end of the character's turn | +1 | 10% | `Trait SpoilsIncorruptible > 0` |

</details>

---

### First to Charge

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Confident Attacker](/Tarnholm/ris-wiki/wiki/traits-c#confident-attacker), [Confident in Defence](/Tarnholm/ris-wiki/wiki/traits-c#confident-in-defence), [Chancer](/Tarnholm/ris-wiki/wiki/traits-c#chancer), [Good When Outnumbered](/Tarnholm/ris-wiki/wiki/traits-g#good-when-outnumbered) · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **First to Charge** | 1 | -1 Command |
| **Glory Hunter** | 3 | -2 Command, +1 Troop Morale |
| **Battle-Hungry Commander** | 5 | -3 Command, +2 Troop Morale |
| **Glorious Fool** · epithet _the Glorious_ | 8 | -4 Command, +3 Troop Morale |

<details>
<summary>What the game says at each level</summary>

**First to Charge** — This man’s enthusiasm for battle is infectious, so much so that he’s often the first to charge. While his energy is admirable, his lack of restraint often leads to some setbacks which seem more the result of bad luck than a lack of talent.

**Glory Hunter** — This general’s enthusiasm for leading charges is famous among his men. He has a habit of leaping into the fray with an unrestrained impulsiveness, which can lead to unexpected victories… or terrible setbacks.

**Battle-Hungry Commander** — This man is the kind of commander that would charge an enemy army single-handedly if he thought it would inspire his troops and bring him glory. His love for battle has won him many loyal followers… and a few who worry about him charging without a care in the world.

**Glorious Fool** — This man inspires his soldiers to follow him to almost certain death. His determined drive to be at the front of the battle has led to some glorious victories, but also many close calls. His soldiers can’t help but be swept up in his enthusiasm, for better or worse.


</details>

<details>
<summary>How it is gained — 14 triggers, after a battle, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| after a battle | +1 | 2% | `WasAttacker and IsGeneral and WonBattle and BattleSuccess = crushing and I_ConflictType Normal and BattleOdds >= 0.5 and BattleOdds < 1.5 and not Toggled gradual trait loss` |
| after a battle | +1 | 2% | `WasAttacker and IsGeneral and WonBattle and BattleSuccess = crushing and I_ConflictType Normal and BattleOdds >= 0.5 and BattleOdds < 1.5 and Toggled gradual trait loss and Trait BadAttacker = 0` |
| after a battle | +1 | 8% | `WasAttacker and IsGeneral and WonBattle and BattleSuccess = crushing and I_ConflictType Normal and BattleOdds >= 0.5 and BattleOdds < 1.5 and Toggled gradual trait loss and Trait BadAttacker > 0` |
| after a battle | +1 | 25% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and I_ConflictType Normal and BattleOdds >= 0.5 and not Toggled gradual trait loss` |
| after a battle | +1 | 25% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait GoodAttacker = 0` |
| after a battle | +1 | 25% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait BadDefender < 3` |
| after a battle | +1 | 25% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and not Toggled gradual trait loss` |
| after a battle | +1 | 50% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait GoodAttacker = 0` |
| after a battle | +1 | 25% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and not Toggled gradual trait loss and CharacterIsLocal` |
| after a battle | +1 | 25% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait GoodDefender = 0 and CharacterIsLocal` |
| after a battle | +1 | 15% | `IsGeneral and not WonBattle and BattleOdds > 1.5 and not Toggled gradual trait loss and PercentageOfArmyKilled > 15` |
| after a battle | +1 | 15% | `IsGeneral and not WonBattle and BattleOdds > 1.5 and Toggled gradual trait loss and Trait GoodCommander = 0 and PercentageOfArmyKilled > 15` |
| after a battle | +1 | 15% | `IsGeneral and not WonBattle and BattleOdds > 1.5 and Toggled gradual trait loss and Trait GoodCommander > 0 and CharacterIsLocal` |
| on coming of age | +1 | 3% | always |

</details>

---

### Firstborn

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence, +1 Fertility

> As the eldest son of an aristocrat, this man bears the weight of great expectations on his shoulders, knowing that if he fails, the family line will be doomed to mediocrity.

<details>
<summary>How it is gained — 1 trigger, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FatherTrait Father > 1 and FatherTrait Father < 3 and Trait FirstBorn < 1` |

</details>

---

### Flaccid

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Fruitful](/Tarnholm/ris-wiki/wiki/traits-f#fruitful) · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Flaccid** | 1 | -1 Fertility |
| **Infertile** | 2 | -2 Fertility |
| **Barren** | 3 | -3 Fertility |

<details>
<summary>What the game says at each level</summary>

**Flaccid** — Some men build empires, others struggle with... well, let’s just say this man won’t be remembered for his fruitfulness. His once great virility seems to have gone into early retirement.

**Infertile** — For all his achievements, this man has one notable shortcoming. The hopes for a large family have faded, his family tree is unlikely to grow any new branches, leaving the household eerily peaceful, with only political matters to occupy his time.

**Barren** — Destined to lead in many things, but not in fatherhood. Unfortunately, not every great man can be prolific in every sense. Despite his many talents, his household remains small and quiet, with no heirs to carry on his name. It seems the gods have decided to bestow him with plenty of wisdom, but not a lineage.


</details>

<details>
<summary>How it is gained — 9 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 3% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| when offered for adoption | +1 | 4% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +1 | 6% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| on coming of age | +1 | 75% | `FatherTrait Infertile >= 1` |
| on coming of age | +1 | 50% | `FatherTrait Infertile >= 2` |
| on coming of age | +1 | 2% | always |
| on coming of age | +1 | 50% | `Trait Infertile >= 1` |
| on coming of age | +1 | 50% | `Trait Infertile >= 2` |
| on marriage | +1 | 4% | always |

</details>

---

### Flexible

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Trustworthy](/Tarnholm/ris-wiki/wiki/traits-t#trustworthy), [Stern](/Tarnholm/ris-wiki/wiki/traits-s#stern), [Humble](/Tarnholm/ris-wiki/wiki/traits-h#humble) · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Flexible** | 1 | -2 Bribe Resistance, -1 Law |
| **Dubious Official** | 4 | -4 Bribe Resistance, -2 Law, -10 Tax Collection, -1 Loyalty, -1 Influence |
| **Corrupt** | 8 | -6 Bribe Resistance, -3 Law, -20 Tax Collection, -2 Influence, -1 Management, -2 Loyalty |
| **Putrid** | 14 | -8 Bribe Resistance, -4 Law, -30 Tax Collection, -3 Influence, -2 Management, -3 Loyalty |

<details>
<summary>What the game says at each level</summary>

**Flexible** — This man is regarded as morally flexible. Somehow, doing the right thing does not come naturally to him.

**Dubious Official** — This man has a growing reputation for dishonesty and suspect dealings.

**Corrupt** — Conscience means nothing to this man; no act that enriches him is unworthy.

**Putrid** — This man is so corrupt, he makes the word “flexible” seem like a compliment. Every decision, every appointment, every order serves his personal enrichment.


</details>

Retinue whose arrival is tied to this trait: [Bandit](/Tarnholm/ris-wiki/wiki/ancillaries-b#bandit), [Grain Speculator](/Tarnholm/ris-wiki/wiki/ancillaries-g#grain-speculator), [Treasurer](/Tarnholm/ris-wiki/wiki/ancillaries-t#treasurer).

<details>
<summary>How it is gained — 40 triggers, on coming of age, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 5% | `Trait STRating < 1 and Trait Selflessness = 1 and Trait Temperament = 1` |
| when offered for marriage | +1 | 5% | `Trait STRating < 1 and Trait Temperament = 1 and Trait Selflessness = 2` |
| when offered for marriage | +1 | 5% | `Trait STRating < 1 and Trait Temperament = 2 and Trait Selflessness = 1` |
| when offered for marriage | +1 | 5% | `Trait STRating < 1 and Trait Temperament = 2 and Trait Selflessness = 2` |
| when offered for marriage | +1 | 10% | `Trait STRating < 1 and Trait Selflessness = 1 and Trait Temperament = 1` |
| when offered for adoption | +1 | 5% | `Trait Selflessness < 3 and Trait LoyaltyLevel < 5` |
| when offered for adoption | +1 | 5% | `Trait STRating < 1 and Trait Selflessness = 1 and Trait Temperament = 1` |
| lesser general offered for adoption | +1 | 5% | `Trait Selflessness < 3 and Trait LoyaltyLevel < 5` |
| lesser general offered for adoption | +1 | 5% | `Trait STRating < 1 and Trait Selflessness = 1 and Trait Temperament = 1` |
| on coming of age | +1 | 20% | `FatherTrait Corrupt >= 1` |
| on coming of age | +1 | 5% | always |
| on coming of age | +1 | 2% | `CultureType egyptian` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalIntelligence > 2 and Trait Ignorance < 1 and Trait Insane <= 1 and SettlementBuildingExists = centralized_mint and Trait TurnsAlive < 5 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalIntelligence > 2 and Trait Ignorance < 1 and Trait Insane <= 1 and SettlementBuildingExists = autonomous_mint and Trait TurnsAlive < 5 and RandomPercent < 10` |
| brother adopted | +1 | 1% | always |
| quaestor investigation minor | +1 | 50% | always |
| quaestor investigation | +3 | 50% | always |
| quaestor investigation major | +6 | 50% | always |
| ending a turn in a settlement | +1 | 1% | `CharacterIsLocal and SettlementOrderLevel law <= 4 and RandomPercent < 11` |
| ending a turn in a settlement | +1 | 1% | `Trait LoyaltyLevel < 6 and DistanceCapital > 160 and not IsFactionLeader and not IsFactionHeir and Trait Humble < 1 and Trait Bored > 1 and CharacterIsLocal and RandomPercent < 30` |
| at the end of the character's turn | +1 | 1% | `Trait Unjust >= 1` |
| at the end of the character's turn | +1 | 1% | `Trait Corrupt >= 1 and not CultureType barbarian and not CultureType dacian and not CultureType brittonic and not CultureType germanic and not CultureType celtiberian` |
| at the end of the character's turn | +1 | 1% | `Trait Corrupt >= 1 and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic or CultureType celtiberian )` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 105000 and Trait Austere < 1 and Trait Upright < 2 and Trait Just < 2 and Trait Selflessness < 5 and Attribute Management < 6 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 150000 and Trait Austere < 2 and Trait Upright < 2 and Trait Just < 2 and Trait Selflessness < 5 and Attribute Management < 6 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 200000 and Trait Austere < 3 and Trait Upright < 3 and Attribute Management < 8 and Trait Selflessness < 5 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 200000 and Trait Austere < 3 and Trait Upright < 3 and Attribute Management < 8 and Trait Selflessness < 5 and Trait Duty > 1 and RandomPercent < 5 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 100000 and GovernorTaxLevel > tax_high and RandomPercent < 5 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 1% | `Trait Favoritism > 0 and RandomPercent < 5 and Trait Duty < 1 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 1% | `Trait Cronyism > 0 and RandomPercent < 5 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 1% | `Trait Nepotism > 0 and RandomPercent < 5 and CharacterIsLocal` |
| at the end of the character's turn | +1 | 1% | `Trait Selflessness < 4 and RandomPercent < 10` |
| at the end of the character's turn | +1 | 3% | `Trait Selflessness < 4 and RandomPercent < 10 and Trait Indebted > 1` |
| at the end of the character's turn | +1 | 3% | `Trait Selflessness < 5 and RandomPercent < 10 and Trait Indebted_Barbarian > 1 and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic or CultureType celtiberian )` |
| ending a turn in a settlement | +1 | 1% | `RemainingMPPercentage > 85 and Trait Ignorance < 1 and Trait Selflessness < 4 and Trait Duty > 1 and Trait AttunedGovernor > 0 and Attribute Influence > 5 and Trait NaturalIntelligence > 2 and Trait NaturalEnergy > 3 and…` |
| at the end of the character's turn | +1 | 5% | `Trait SpoilsScrooge > 0` |
| at the end of the character's turn | +1 | 5% | `Trait SpoilsPopulist > 0` |
| at the end of the character's turn | +1 | 5% | `Trait SpoilsIncompetent > 0` |
| at the end of the character's turn | +1 | 10% | `Trait SpoilsCorrupt > 0` |
| ending a turn in a settlement | +1 | 1% | `Trait Mercenary_Connections > 2 and Trait Indebted < 4 and not CultureType barbarian and not CultureType dacian and not CultureType brittonic and not CultureType germanic and not CultureType celtiberian and RandomPercent…` |

</details>

---

### Fluent Speaker

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Ignorant](/Tarnholm/ris-wiki/wiki/traits-i#ignorant), [Tedious Speaker](/Tarnholm/ris-wiki/wiki/traits-t#tedious-speaker) · cannot fall back below level 1 · never on 4 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Fluent Speaker** | 3 | +1 Influence |
| **Skilled Debater** | 6 | +1 Influence, +1 Management |
| **Rhetorical Expert** | 9 | +2 Influence, +1 Management |

<details>
<summary>What the game says at each level</summary>

**Fluent Speaker** — This man speaks well, influencing many of his listeners with well-reasoned arguments.

**Skilled Debater** — Skilled in the arts of debate and rhetoric, this man rarely finds himself on the losing side of a debate.

**Rhetorical Expert** — Although skilled in public debate, this man's arguments are often abstract and over-blown for those with simpler tastes.


</details>

<details>
<summary>Cultures that never receive it (4)</summary>

[Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian)

</details>

Retinue whose arrival is tied to this trait: [Antipater of Sidon](/Tarnholm/ris-wiki/wiki/ancillaries-a#antipater-of-sidon), [Asclepiades](/Tarnholm/ris-wiki/wiki/ancillaries-a#asclepiades), [Asclepiades of Samos](/Tarnholm/ris-wiki/wiki/ancillaries-a#asclepiades-of-samos), [Deimachus](/Tarnholm/ris-wiki/wiki/ancillaries-d#deimachus), [Dionysius Thrax](/Tarnholm/ris-wiki/wiki/ancillaries-d#dionysius-thrax), [Fable Weaver](/Tarnholm/ris-wiki/wiki/ancillaries-f#fable-weaver), [Lycortas of Megalopolis](/Tarnholm/ris-wiki/wiki/ancillaries-l#lycortas-of-megalopolis), [Posidippus](/Tarnholm/ris-wiki/wiki/ancillaries-p#posidippus), [Quintus Roscius Gallus](/Tarnholm/ris-wiki/wiki/ancillaries-q#quintus-roscius-gallus), [Senior Envoy](/Tarnholm/ris-wiki/wiki/ancillaries-s#senior-envoy).

<details>
<summary>How it is gained — 12 triggers, on coming of age, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for marriage | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for adoption | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| lesser general offered for adoption | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| on coming of age | +1 | 20% | `FatherTrait RhetoricSkill >= 1` |
| on coming of age | +1 | 15% | `Trait NaturalCharisma >= 3` |
| on coming of age | +1 | 3% | always |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalIntelligence > 3 and RandomPercent < 10 and SettlementBuildingExists >= academy and Trait Ignorance < 1 and Trait Insane <= 1 and not RemasteredEducation and Trait TurnsAlive < 4` |
| ending a turn in a settlement | +1 | 2% | `Trait NaturalIntelligence > 3 and RandomPercent < 40 and SettlementBuildingExists >= academy and Trait Ignorance < 1 and Trait Insane <= 1 and RemasteredEducation and Trait TurnsAlive < 4` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalIntelligence > 2 and RandomPercent < 40 and SettlementBuildingExists >= scriptorium and Trait Ignorance < 1 and Trait Insane <= 1 and not RemasteredEducation and Trait TurnsAlive < 5` |
| ending a turn in a settlement | +1 | 2% | `Trait NaturalIntelligence > 2 and RandomPercent < 40 and SettlementBuildingExists >= scriptorium and Trait Ignorance < 1 and Trait Insane <= 1 and RemasteredEducation and Trait TurnsAlive < 5` |
| ending a turn in a settlement | +1 | 2% | `Trait NaturalIntelligence > 3 and Trait Ignorance < 1 and Trait Insane <= 1 and SettlementBuildingExists = ludus_magnus and RemasteredEducation and Trait TurnsAlive < 4` |

</details>

---

### Focused

Appears on family members — generals, governors, leaders · **2** levels · pulls against [Preoccupied](/Tarnholm/ris-wiki/wiki/traits-p#preoccupied), [Weary Governor](/Tarnholm/ris-wiki/wiki/traits-w#weary-governor), [Rather Lazy](/Tarnholm/ris-wiki/wiki/traits-r#rather-lazy) · at most **30** characters may hold it · cannot fall back below level 3.

| Level | At points | Effects |
|---|---:|---|
| **Focused** | 1 | +1 Management |
| **Intent** | 2 | +2 Management |

<details>
<summary>What the game says at each level</summary>

**Focused** — This man’s devotion to his work is an example to others. The passion with which he goes about his task inspires those beneath him to work harder under his supervision.

**Intent** — Burning the midnight oil is nothing new to this man, his intensity in carrying out his duties is a characteristic you would do well to inspire in more of your followers.


</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait NaturalIntelligence > 3 and Trait Distracted < 1 and Trait Perpetual_Latecomer < 1 and Trait Absentminded_Professor < 1 and Trait Temperament > 2 and RandomPercent < 10` |

</details>

---

### Follower of Artemis Pergaia

Appears on family members — generals, governors, leaders · at most **5** characters may hold it · never on 15 of the cultures.

**Effects:** +1 Influence

> This man venerates the Pergaian Artemis. Her main sanctuary is located at Perge in Pamphylia and hosts an annual festival for everyone who prays to the goddess. amphylians have spread the cult to Pisidia, Caria, Rhodes, the Aegean islands and even as far as western Greece, where the Ambrakiotes possess a famous stela of the goddess. In her cult, West and East meet: on the coinage of Pamphylia and Pisidia she appears either as the Greek huntress Artemis in a long, flowing dress with bow and torch, or as an aniconic baitylos that corresponds to the traditions of the Levant and the adjacent deserts.

<details>
<summary>Cultures that never receive it (15)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `IsGeneral and Trait Pious > 2 and Trait BeingPamphylian > 0 and Trait Sinuri_Follower = 0 and Trait Zeus_Labraundios = 0 and Trait Koloenian_Artemis_Follower = 0 and Trait Artemis_Pergaia_Follower = 0` |
| ending a turn in a settlement | +1 | 1% | `IsGeneral and Trait Pious > 2 and Trait BeingPamphylianGreek > 0 and Trait Sinuri_Follower = 0 and Trait Zeus_Labraundios = 0 and Trait Koloenian_Artemis_Follower = 0 and Trait Artemis_Pergaia_Follower = 0` |

</details>

---

### Follower of Koloënian Artemis

Appears on family members — generals, governors, leaders · pulls against [Follower of Zeus Chrysaoreus](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-chrysaoreus), [Follower of Zeus Labraundios](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-labraundios), [Follower of Sinuri](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-sinuri), [Follower of Zeus Olbios](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-olbios), [Follower of Kybêlê](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-kyb-l) · at most **10** characters may hold it · never on 15 of the cultures.

**Effects:** +1 Influence

> This man venerates the Koloënian Artemis, the goddess of the hunt. This version of Artemis was often depicted wearing a long dress and she was especially popular among the Lydians. Her main sanctuary was found at Lake Gygaia, and it is said that at the annual festivals, the baskets dance. This may only refer to the baskets worn on the heads of the dancing maidens, however.

<details>
<summary>Cultures that never receive it (15)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `IsGeneral and Trait PublicFaith > 1 and Trait BeingLydian > 0 and HasResource asia_minor and Trait Koloenian_Artemis_Follower = 0 and Trait Zeus_Labraundios = 0` |

</details>

---

### Follower of Kybêlê

Appears on family members — generals, governors, leaders · pulls against [Follower of Zeus Labraundios](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-labraundios), [Follower of Sinuri](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-sinuri), [Follower of Koloënian Artemis](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-kolo-nian-artemis), [Follower of Zeus Chrysaoreus](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-chrysaoreus) · at most **6** characters may hold it · never on 13 of the cultures.

**Effects:** -1 Influence, -1 Unrest, -1 Management

> The rituals of Kybêlê in its traditional Phrygian form or the more restrained Greek form are decadent and they attract a certain follower. The call of the flutes, the intermingling of forms, the ritual cries, the beating of the drum accompanied by the aulos, and all this under the watch of the Galloi, the eunuch priests of the great mother. Those who experience these rituals are a varied sort, from former tyrants to those who simply wish to enjoy themselves in the intoxicating violent rituals of the Kybêlê cult.

<details>
<summary>Cultures that never receive it (13)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `Trait Pious > 2 and Trait Zeus_Olbios_Follower = 0 and Trait Zeus_Chrysaoreus_Follower = 0 and Trait Zeus_Labraundios = 0 and Trait Follower_Kybele = 0 and HasResource asia_minor and ( CultureType greek or CultureType w_…` |
| ending a turn in a settlement | +1 | 1% | `Trait ReligiousMania > 2 and Trait Zeus_Olbios_Follower = 0 and Trait Zeus_Chrysaoreus_Follower = 0 and Trait Zeus_Labraundios = 0 and Trait Follower_Kybele = 0 and Trait Koloenian_Artemis_Follower = 0 and HasResource as…` |

</details>

---

### Follower of Sinuri

Appears on family members — generals, governors, leaders · pulls against [Follower of Zeus Chrysaoreus](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-chrysaoreus), [Follower of Zeus Labraundios](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-labraundios), [Follower of Koloënian Artemis](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-kolo-nian-artemis), [Follower of Zeus Olbios](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-olbios) · at most **10** characters may hold it · never on 15 of the cultures.

**Effects:** +1 Influence

> This man lives between two worlds, the mountain sanctuary of Sinuri, where he spends his day, and the polis of Mylasa. The world he grew up in has changed since the syngeneia (kinship group) of Pormounous from Mylasa has gained control over the temenos (sacred zone) of Sinuri and year by year the sanctuary's bond with the polis is deepening. Yet, this man pays little attention to it - though his children may - as he works to serve his god and syngeneia.

<details>
<summary>Cultures that never receive it (15)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `IsGeneral and Trait PublicFaith > 1 and Trait BeingCarian > 0 and HasResource asia_minor and Trait Sinuri_Follower = 0 and Trait Zeus_Labraundios = 0 and Trait Koloenian_Artemis_Follower = 0` |

</details>

---

### Follower Of Zalmoxis

Appears on family members — generals, governors, leaders · pulls against [Archon Hiereon Zalmoxou](/Tarnholm/ris-wiki/wiki/traits-a#archon-hiereon-zalmoxou) · at most **8** characters may hold it · never on 14 of the cultures.

**Effects:** -1 Command, +1 Troop Morale

> His heart-felt belief in Zalmoxis and zeal during rituals and ceremonies has not gone unnoticed by his men. However, his dogmatic manner of handling problems may let the fate of his troops be decided through signs rather than odds.

<details>
<summary>Cultures that never receive it (14)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `Trait Pious > 1 and ( FactionType odrysians or FactionType paeonia or FactionType bithynia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType denthe…` |

</details>

---

### Follower of Zeus Chrysaoreus

Appears on family members — generals, governors, leaders · pulls against [Follower of Zeus Labraundios](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-labraundios), [Follower of Sinuri](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-sinuri), [Follower of Koloënian Artemis](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-kolo-nian-artemis), [Follower of Zeus Olbios](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-olbios), [Follower of Kybêlê](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-kyb-l) · at most **10** characters may hold it · never on 15 of the cultures.

**Effects:** +1 Influence

> This man venerates the Chrysaorian Zeus, one of the main gods of Caria who is honoured by its many syngeneiai (kinship groups) and resides in a magnificent sanctuary near Stratonikeia. The Zeus of the golden sword is a symbol of Caria and the Chrysaorian League, which is why he is so dear to this man's heart.

<details>
<summary>Cultures that never receive it (15)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 5% | `IsGeneral and Trait NaturalEnergy < 4 and Trait NaturalIntelligence < 4 and Trait Pious > 1 and FactionType chrysaoria and Trait Zeus_Chrysaoreus_Follower = 0` |
| ending a turn in a settlement | +1 | 5% | `IsGeneral and Trait NaturalEnergy < 4 and Trait NaturalIntelligence < 4 and Trait PublicFaith > 2 and FactionType chrysaoria and Trait Zeus_Chrysaoreus_Follower = 0` |

</details>

---

### Follower of Zeus Labraundios

Appears on family members — generals, governors, leaders · pulls against [Follower of Zeus Chrysaoreus](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-chrysaoreus), [Follower of Koloënian Artemis](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-kolo-nian-artemis), [Follower of Sinuri](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-sinuri), [Follower of Zeus Olbios](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-olbios), [Follower of Kybêlê](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-kyb-l) · at most **10** characters may hold it · never on 15 of the cultures.

**Effects:** +1 Influence

> This man venerates the Labraundian Zeus, one of the main gods of Caria who is honoured both by the syngeneiai (kinship groups) of Caria and the Mysians and Lydians. No matter where he comes from, he treks the 60 stadia long sacred way from Mylasa to Labraunda with the same fervor.

<details>
<summary>Cultures that never receive it (15)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `IsGeneral and Trait Pious > 1 and not FactionType chrysaoria and HasResource asia_minor and ( CultureType greek or CultureType w_hellenistic or CultureType e_hellenistic or CultureType anatolian or CultureType iranian ) …` |
| ending a turn in a settlement | +1 | 1% | `IsGeneral and Trait PublicFaith > 1 and not FactionType chrysaoria and HasResource asia_minor and ( CultureType greek or CultureType w_hellenistic or CultureType e_hellenistic or CultureType anatolian or CultureType iran…` |

</details>

---

### Follower of Zeus Olbios

Appears on family members — generals, governors, leaders · pulls against [Follower of Zeus Labraundios](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-labraundios), [Follower of Sinuri](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-sinuri), [Follower of Koloënian Artemis](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-kolo-nian-artemis), [Follower of Zeus Chrysaoreus](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-zeus-chrysaoreus), [Follower of Kybêlê](/Tarnholm/ris-wiki/wiki/traits-f#follower-of-kyb-l) · at most **10** characters may hold it · never on 15 of the cultures.

**Effects:** +1 Law

> This man venerates the Olbia Zeus, whose sanctuary is located deep in the mountains of Kilikia Tracheia ("rough Cilicia"). Founded by Ajax, son of Teukros, it became the most important sanctuary in Cilicia and its priests reign it like kings. The throne in the temple remains vacant, however, but for the thunderbolt of Zeus himself, who reigns the Kosmos supreme. His followers will make sure that it will never be stolen, not even by a demigod.

<details>
<summary>Cultures that never receive it (15)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 5% | `IsGeneral and Trait Pious > 1 and Trait Zeus_Olbios_Follower = 0 and Trait Zeus_Chrysaoreus_Follower = 0 and Trait Zeus_Labraundios = 0 and Trait Koloenian_Artemis_Follower = 0 and HasResource asia_minor and ( CultureTyp…` |

</details>

---

### Fond of Dalmatian Carrots

Appears on family members — generals, governors, leaders · at most **6** characters may hold it · never on 15 of the cultures.

**Effects:** +1 Fertility, +1 Hit Points

> It’s not often a vegetable earns a man’s devotion, but the wild Dalmatian carrot is no ordinary root. This man is a big fan of eating it and it's easy to see why. Packed with flavour and vigor, these carrots have bestowed upon him remarkable vitality. When not on the battlefield, you’ll find him eating carrots away, ensuring his strength (and his family) continues to grow.

<details>
<summary>Cultures that never receive it (15)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 10% | `CultureType illyrian and IsGeneral and Trait Dalmatian_Carrot < 1 and SettlementName Delmium` |
| ending a turn in a settlement | +1 | 2% | `CultureType illyrian and IsGeneral and Trait Dalmatian_Carrot < 1 and HasResource aor_southern_illyrian` |

</details>

---

### Fond of Discordant Rhymes

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Fond of Ribald Rhymes](/Tarnholm/ris-wiki/wiki/traits-f#fond-of-ribald-rhymes), [Outstanding Speaker](/Tarnholm/ris-wiki/wiki/traits-o#outstanding-speaker) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Fond of Discordant Rhymes** | 4 | -1 Influence |
| **Bad Poet** | 8 | -2 Influence |
| **Vogon Poet** | 16 | -3 Influence |

<details>
<summary>What the game says at each level</summary>

**Fond of Discordant Rhymes** — Despite his best efforts, those forced to listen to his poetry can only look with discomfort at his efforts.

**Bad Poet** — This man’s poetry has the power to turn a pleasant evening into a test of endurance, as his listeners struggle to stay awake.

**Vogon Poet** — This man's verses are so horrible that it causes physical pain to his listeners. And who would not feel pain to hear such a thing?


</details>

Retinue whose arrival is tied to this trait: [Terrible Poet](/Tarnholm/ris-wiki/wiki/ancillaries-t#terrible-poet).

<details>
<summary>How it is gained — 35 triggers, on coming of age, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| on coming of age | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy > 2` |
| on coming of age | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| on coming of age | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for marriage | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| when offered for marriage | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy > 2` |
| when offered for marriage | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for marriage | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for adoption | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| when offered for adoption | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy > 2` |
| when offered for adoption | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for adoption | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| lesser general offered for adoption | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy > 2` |
| lesser general offered for adoption | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| at the start of the character's turn | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3 and Trait ICERating < 1 and AgentType = family` |
| at the start of the character's turn | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy > 2 and Trait ICERating < 1 and AgentType = family` |
| at the start of the character's turn | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3 and Trait ICERating < 1 and AgentType = family` |
| at the start of the character's turn | +4 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2 and Trait ICERating < 1 and AgentType = family` |
| on coming of age | +4 | 5% | `Trait NaturalIntelligence < 3` |
| on coming of age | +1 | 15% | `Trait NaturalIntelligence < 3` |
| on coming of age | +1 | 10% | `Trait NaturalIntelligence < 3` |
| on coming of age | +4 | 5% | `CultureType carthaginian and Trait Ignorance > 0 and Trait Scholarly < 1 and Trait Unschooled < 1 and Trait CarthageEducation < 1 and Trait NaturalIntelligence < 3` |
| on coming of age | +1 | 10% | `CultureType carthaginian and Trait Ignorance > 0 and Trait Scholarly < 1 and Trait Unschooled < 1 and Trait CarthageEducation < 1 and Trait NaturalIntelligence < 3` |
| on coming of age | +1 | 10% | `CultureType carthaginian and Trait Ignorance > 0 and Trait Scholarly < 1 and Trait Unschooled < 1 and Trait CarthageEducation < 1 and Trait NaturalIntelligence < 3` |
| on coming of age | +1 | 10% | `CultureType carthaginian and Trait Ignorance > 0 and Trait Scholarly < 1 and Trait Unschooled < 1 and Trait CarthageEducation < 1 and Trait NaturalIntelligence < 3` |
| on coming of age | +4 | 5% | `CultureType greek and Trait Ignorance > 0 and Trait Scholarly < 1 and Trait Unschooled < 1 and Trait NaturalIntelligence < 3` |
| on coming of age | +1 | 10% | `CultureType greek and Trait Ignorance > 0 and Trait Scholarly < 1 and Trait Unschooled < 1 and Trait NaturalIntelligence < 3` |
| on coming of age | +1 | 10% | `CultureType greek and Trait Ignorance > 0 and Trait Scholarly < 1 and Trait Unschooled < 1 and Trait NaturalIntelligence < 3` |
| on coming of age | +1 | 10% | `CultureType greek and Trait Ignorance > 0 and Trait Scholarly < 1 and Trait Unschooled < 1 and Trait NaturalIntelligence < 3` |
| ending a turn in a settlement | +1 | 2% | `IsGeneral and ( Trait Uninterested_Languages < 2 or Trait Uninterested_Humanities < 2 or Trait Uninterested_Sciences < 2 or Trait Uninterested_Military < 2 ) and Trait Scholarly < 1 and RandomPercent < 10 and Trait Natur…` |
| at the end of the character's turn | +1 | 2% | `IsGeneral and ( Trait Uninterested_Languages < 2 or Trait Uninterested_Humanities < 2 or Trait Uninterested_Sciences < 2 or Trait Uninterested_Military < 2 ) and Trait Ignorance > 0 and RandomPercent < 10 and Trait Natur…` |
| ending a turn in a settlement | +1 | 3% | `Trait Uninterested_Languages = 1 and RandomPercent < 10 and Trait NaturalEnergy < 4 and Trait NaturalIntelligence < 3` |
| ending a turn in a settlement | +1 | 3% | `Trait Uninterested_Humanities = 1 and RandomPercent < 10 and Trait NaturalEnergy < 4 and Trait NaturalIntelligence < 3` |

</details>

---

### Fond of Linguistics

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Uninterested Linguist](/Tarnholm/ris-wiki/wiki/traits-u#uninterested-linguist) · cannot fall back below level 3 · never on 9 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Fond of Linguistics** | 2 | +2 Trading |
| **Student of Linguistics** | 4 | +1 Personal Security, +5 Trading |
| **Scholar of Linguistics** | 8 | +2 Influence, +2 Personal Security, +10 Trading |

<details>
<summary>What the game says at each level</summary>

**Fond of Linguistics** — This man has developed an appreciation for foreign languages and cultures, dedicating time to learning basic communication skills in several tongues. His growing linguistic abilities prove valuable in trade negotiations and diplomatic encounters, opening doors that remain closed to others.

**Student of Linguistics** — This man has committed himself to serious linguistic study and is constantly practicing. While he’s not fluent yet, his expanding vocabulary and cultural understanding improve his effectiveness in negotiations and provide valuable intelligence-gathering capabilities.

**Scholar of Linguistics** — This man collects languages the way some collect coins. He’s fluent in more tongues than anyone else, which makes him indispensable in diplomatic negotiations and trade missions. His talent for understanding others ensures he’s always one step ahead of his rivals.


</details>

<details>
<summary>Cultures that never receive it (9)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan)

</details>

Retinue whose arrival is tied to this trait: [Biographer](/Tarnholm/ris-wiki/wiki/ancillaries-b#biographer), [Historian](/Tarnholm/ris-wiki/wiki/ancillaries-h#historian), [Kallimachos - Epigrammata](/Tarnholm/ris-wiki/wiki/ancillaries-k#kallimachos-epigrammata), [Librarian](/Tarnholm/ris-wiki/wiki/ancillaries-l#librarian).

<details>
<summary>How it is gained — 19 triggers, at the end of the character's turn, on coming of age, ending a turn in a settlement, when offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `not CharacterIsLocal and IsGeneral and InEnemyLands and Trait NaturalIntelligence > 2 and Trait NaturalEnergy > 2 and RandomPercent < 30` |
| on coming of age | +2 | 10% | `Trait Scholarly > 0 and Trait Ignorance < 1 and FatherTrait Scholarly > 1 and Trait Unschooled < 1 and Trait NaturalIntelligence > 3` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalEnergy > 2 and ( Trait Interested_Sciences < 2 or Trait Interested_Humanities < 2 or Trait Interested_Languages < 2 or Trait Interested_Military < 2 ) and Trait Ignorance < 1 and Trait Scholarly > 0 and Sett…` |
| ending a turn in a settlement | +1 | 3% | `Trait NaturalEnergy > 3 and Trait Interested_Languages > 1 and Trait Interested_Languages < 3 and SettlementBuildingExists >= academy and Trait NaturalIntelligence > 3 and Trait TurnsAlive < 5` |
| ending a turn in a settlement | +1 | 2% | `Trait NaturalEnergy > 3 and Trait Interested_Languages > 1 and Trait Interested_Languages < 3 and SettlementBuildingExists >= academy and Trait NaturalIntelligence > 3 and Trait Duty > 0 and Trait TurnsAlive < 5` |
| ending a turn in a settlement | +1 | 2% | `Trait NaturalEnergy > 2 and Trait Interested_Languages > 1 and Trait Interested_Languages < 3 and SettlementBuildingExists >= academy and Trait NaturalIntelligence > 3 and Trait Scholarly_Upbringing > 0 and Trait TurnsAl…` |
| ending a turn in a settlement | +1 | 1% | `Trait Interested_Humanities > 1 and Trait NaturalIntelligence > 3 and Trait NaturalCharisma > 3 and Trait Scholarly > 1 and Trait Interested_Languages < 3` |
| on coming of age | +2 | 10% | `Trait NaturalIntelligence = 3 and Trait NaturalEnergy > 2` |
| on coming of age | +3 | 20% | `Trait NaturalIntelligence = 4 and Trait NaturalEnergy > 2` |
| on coming of age | +3 | 30% | `Trait NaturalIntelligence = 5 and Trait NaturalEnergy > 2` |
| when offered for adoption | +2 | 15% | `Trait NaturalIntelligence = 3 and Trait NaturalEnergy > 2` |
| when offered for adoption | +3 | 20% | `Trait NaturalIntelligence = 4 and Trait NaturalEnergy > 2` |
| when offered for adoption | +3 | 25% | `Trait NaturalIntelligence = 5 and Trait NaturalEnergy > 2` |
| when offered for marriage | +2 | 10% | `Trait NaturalIntelligence = 3 and Trait NaturalEnergy > 2` |
| when offered for marriage | +2 | 20% | `Trait NaturalIntelligence = 4 and Trait NaturalEnergy > 2` |
| when offered for marriage | +2 | 25% | `Trait NaturalIntelligence = 5 and Trait NaturalEnergy > 2` |
| lesser general offered for adoption | +3 | 10% | `Trait NaturalIntelligence = 3 and Trait NaturalEnergy > 2` |
| lesser general offered for adoption | +3 | 20% | `Trait NaturalIntelligence = 4 and Trait NaturalEnergy > 2` |
| lesser general offered for adoption | +3 | 30% | `Trait NaturalIntelligence = 5 and Trait NaturalEnergy > 2` |

</details>

---

### Fond of Ribald Rhymes

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Ignorant](/Tarnholm/ris-wiki/wiki/traits-i#ignorant), [Tedious Speaker](/Tarnholm/ris-wiki/wiki/traits-t#tedious-speaker), [Fond of Discordant Rhymes](/Tarnholm/ris-wiki/wiki/traits-f#fond-of-discordant-rhymes) · cannot fall back below level 1 · never on 1 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Fond of Ribald Rhymes** | 2 | +1 Influence |
| **Poet** | 4 | +2 Influence |
| **Epic Poet** | 6 | +2 Influence, +1 Local Popularity |

<details>
<summary>What the game says at each level</summary>

**Fond of Ribald Rhymes** — This man's poetic education produces clever rhymes that entertain and impress, revealing his keen intellect.

**Poet** — A poet of some standing, this man can regale his friends with his own great epics on almost any subject.

**Epic Poet** — This man cannot resist quoting his own extravagant verses at every opportunity. As far as his listeners are concerned this is a mixed blessing, but there’s no denying his talent.


</details>

<details>
<summary>Cultures that never receive it (1)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian)

</details>

Retinue whose arrival is tied to this trait: [Aratus](/Tarnholm/ris-wiki/wiki/ancillaries-a#aratus), [Herodas](/Tarnholm/ris-wiki/wiki/ancillaries-h#herodas), [Homerus of Byzantium](/Tarnholm/ris-wiki/wiki/ancillaries-h#homerus-of-byzantium), [Limenius](/Tarnholm/ris-wiki/wiki/ancillaries-l#limenius), [Lucilius](/Tarnholm/ris-wiki/wiki/ancillaries-l#lucilius), [Lucius Afranius](/Tarnholm/ris-wiki/wiki/ancillaries-l#lucius-afranius), [Lucius Livius Andronicus](/Tarnholm/ris-wiki/wiki/ancillaries-l#lucius-livius-andronicus), [Marcus Pacuvius](/Tarnholm/ris-wiki/wiki/ancillaries-m#marcus-pacuvius), [Parthenius of Nicaea](/Tarnholm/ris-wiki/wiki/ancillaries-p#parthenius-of-nicaea), [Phaedimus of Bisanthe](/Tarnholm/ris-wiki/wiki/ancillaries-p#phaedimus-of-bisanthe), [Poet](/Tarnholm/ris-wiki/wiki/ancillaries-p#poet), [Priest of Anahit](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), and 9 more.

<details>
<summary>How it is gained — 5 triggers, on coming of age, ending a turn in a settlement, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 6% | `CultureType greek` |
| on coming of age | +1 | 4% | `CultureType greek` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalIntelligence > 2 and RandomPercent < 40 and SettlementBuildingExists >= scriptorium and Trait Ignorance < 1 and Trait Insane <= 1 and not RemasteredEducation and Trait TurnsAlive < 5` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalIntelligence > 2 and RandomPercent < 40 and SettlementBuildingExists >= scriptorium and Trait Ignorance < 1 and Trait Insane <= 1 and RemasteredEducation and Trait TurnsAlive < 5` |
| at the end of the character's turn | +1 | 1% | `Trait PoeticSkill >= 1` |

</details>

---

### Foolish Conspirator

Appears on every character, agents included · **3** levels · pulls against [Plotter](/Tarnholm/ris-wiki/wiki/traits-p#plotter) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Foolish Conspirator** | 2 | -1 Subterfuge |
| **Inept Plotter** | 4 | -2 Subterfuge |
| **Pathetic Schemer** | 8 | -3 Subterfuge |

<details>
<summary>What the game says at each level</summary>

**Foolish Conspirator** — This man believes that he has a talent for plotting. He may be the only person fooled by his own schemes.

**Inept Plotter** — This man readily indulges his conspiratorial urges, although his scheming is completely incompetent.

**Pathetic Schemer** — This man's left hand would readily plot against his right, but would he notice? His skills as a conspirator are worthless.


</details>

<details>
<summary>How it is gained — 1 trigger, sabotage mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| sabotage mission | +1 | 40% | `not MissionSucceeded` |

</details>

---

### Forced Marching Expert

Appears on family members — generals, governors, leaders · pulls against [Poor Disciplinarian](/Tarnholm/ris-wiki/wiki/traits-p#poor-disciplinarian), [Procrastinator](/Tarnholm/ris-wiki/wiki/traits-p#procrastinator) · at most **20** characters may hold it.

**Effects:** +4 Movement Points

> This man has a talent for getting his men to give 110%. This may be due to force of will or personality, special insight or knowledge he's gained from subordinates, or even fear!

<details>
<summary>How it is gained — 3 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 2% | `Trait Disciplinarian > 0 and Trait ForcedMarchingExpert < 1 and Trait NaturalEnergy > 3` |
| at the end of the character's turn | +1 | 2% | `Trait LogisticalSkill > 0 and Trait ForcedMarchingExpert < 1 and Trait NaturalEnergy > 3` |
| at the end of the character's turn | +1 | 1% | `not EndedInSettlement and RemainingMPPercentage < 30 and Trait ForcedMarchingExpert < 1 and Trait NaturalEnergy > 3 and not AtSea` |

</details>

---

### Foreign Interests

Appears on every character, agents included · **4** levels · at most **10** characters may hold it · never on 5 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Foreign Interests** | 3 | -1 Influence, -2 Bribe Resistance, -1 Personal Security |
| **Dresses Like A Foreigner** | 4 | -1 Influence, -4 Bribe Resistance, -2 Personal Security |
| **Vulgar Foreign Tastes** | 5 | -2 Influence, -6 Bribe Resistance, -3 Personal Security |
| **Awful Foreign Affectation** · epithet _the "Greek Lover"_ | 8 | -2 Influence, -8 Bribe Resistance, -4 Personal Security |

<details>
<summary>What the game says at each level</summary>

**Foreign Interests** — This man's interest in unpleasant Greek culture has been noted, and is disapproved of by many true Romans.

**Dresses Like A Foreigner** — This man's effeminate taste for foreign culture and Greek lifestyle is seen as unpleasant and not "true Roman".

**Vulgar Foreign Tastes** — This man's delight in a wide range of undoubtedly dubious Greek activities is seen as deeply unhealthy and... wrong.

**Awful Foreign Affectation** — This man'th affected lithp ith deeply annoying to the many who wipe away hith thpittle during converthationth. And he callth himthelf a Wohman... well, weahlly!


</details>

<details>
<summary>Cultures that never receive it (5)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `Trait Temperament > 3 and HasResource aor_greek and Trait ForeignTastesRomanVice < 4 and Trait Xenophilia > 1 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |

</details>

---

### Forgets Watchwords

Appears on family members — generals, governors, leaders · pulls against [Uses Strong Watchwords](/Tarnholm/ris-wiki/wiki/traits-u#uses-strong-watchwords), [Uses Good Watchwords](/Tarnholm/ris-wiki/wiki/traits-u#uses-good-watchwords), [Uses Weak Watchwords](/Tarnholm/ris-wiki/wiki/traits-u#uses-weak-watchwords), [No Watchwords](/Tarnholm/ris-wiki/wiki/traits-n#no-watchwords) · at most **10** characters may hold it.

**Effects:** -1 Troop Morale, -3 Public Security

> 'Erm, right... Hermes... No Hermes was for yesterday's patrol… Wait, is it Zeus? Zeus the Watcher maybe? Look it's me, just let me through!' This man is forgetful and careless with the watchword whenever he returns to camp or encounters a patrol of his soldiers. His men often find themselves rolling their eyes and just not bothering with it all. He sometimes even carries it written down on him, easily read by an enemy who gets a hold of it if worse comes to worst. A bad example to set.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait GeneralExperience > 1 and Trait Distracted > 0 and InEnemyLands and ( CultureType greek or CultureType w_hellenistic or CultureType e_hellenistic ) and Trait Forgets_Watchwords < 1` |
| at the end of the character's turn | +1 | 2% | `Trait GeneralExperience > 1 and ( Trait TurnsAlive > 4 or Trait Ignorance > 0 or Trait BadCommander > 0 or Trait Bad_Scout > 0 or Trait BadAmbusher > 0 or Trait BadGeneral > 1 or Trait BadDisciplinarian > 1 or Trait Drin…` |

</details>

---

### Forgets Watchwords (Forgets Watchwords Cart)

Appears on family members — generals, governors, leaders · pulls against [Uses Strong Watchwords](/Tarnholm/ris-wiki/wiki/traits-u#uses-strong-watchwords-strong-watchwords-cart), [Uses Good Watchwords](/Tarnholm/ris-wiki/wiki/traits-u#uses-good-watchwords-uses-watchwords-cart), [Uses Weak Watchwords](/Tarnholm/ris-wiki/wiki/traits-u#uses-weak-watchwords-weak-watchwords-cart), [No Watchwords](/Tarnholm/ris-wiki/wiki/traits-n#no-watchwords-no-watchwords-cart) · at most **10** characters may hold it.

**Effects:** -1 Troop Morale, -3 Public Security

> 'Erm, right... Baal Hamon... Oh no, Baal Hamon was for yesterday's patrol… Wait, is it Baal Shamim? Baal Sapon maybe? Look it's me, just let me through!' This man is forgetful and careless with the watchword whenever he returns to camp or encounters a patrol of his soldiers. His men often find themselves rolling their eyes and just not bothering with it all. He sometimes even carries it written down on him, easily read by an enemy who gets a hold of it if worse comes to worst. A bad example to set.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait GeneralExperience > 1 and Trait Distracted > 0 and InEnemyLands and CultureType carthaginian and Trait Forgets_Watchwords_Cart < 1 and Trait Uses_Watchwords_Cart < 1 and Trait Weak_Watchwords_Cart < 1 and Trait Str…` |
| at the end of the character's turn | +1 | 2% | `Trait GeneralExperience > 1 and ( Trait TurnsAlive > 4 or Trait Ignorance > 0 or Trait BadCommander > 0 or Trait BadAmbusher > 0 or Trait BadGeneral > 0 or Trait BadDisciplinarian > 0 or Trait Drink > 1 or Trait NaturalI…` |

</details>

---

### Former Aedile

Appears on family members — generals, governors, leaders · pulls against [Aedile](/Tarnholm/ris-wiki/wiki/traits-a#aedile), [Praetor](/Tarnholm/ris-wiki/wiki/traits-p#praetor), Restore Former Aedile · never on 21 of the cultures.

**Effects:** +1 Personal Security

> This man has held the position of Aedile.

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 3 triggers, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | +1 | 100% | `Trait Senatorial = 1 and Trait Civil_Career_Restriction > 3 and Trait Praetor = 1 and Trait Former_Aedile = 1` |
| at the start of the character's turn | +2 | 100% | `Trait Aedile > 0 and FactionLeaderTrait Aedile_Election > 0 and Trait Roman_Provincial_Governor = 0 and Trait Restore_Former_Censor = 0 and Trait Restore_Censor = 0 and Trait Restore_Proconsul = 0 and Trait Restore_Consu…` |
| at the start of the character's turn | +2 | 100% | `IsGeneral and Trait Restore_Former_Aedile = 1 and Trait Roman_Provincial_Governor = 0` |

</details>

---

### Former Censor

Appears on family members — generals, governors, leaders · pulls against [Censor](/Tarnholm/ris-wiki/wiki/traits-c#censor), Restore Former Censor, [Princeps Senatus](/Tarnholm/ris-wiki/wiki/traits-p#princeps-senatus) · never on 21 of the cultures.

**Effects:** +2 Personal Security, +1 Law

> This man has held the position of Censor.

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 3 triggers, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | +2 | 100% | `Trait Patrician = 1 and not Trait Senate_Outcome_Bad > 2 and Trait Civil_Career_Restriction > 5 and Trait Quaestor = 0 and Trait Former_Quaestor = 0 and Trait Aedile = 0 and Trait Former_Aedile = 0 and Trait Curule_Aedil…` |
| at the start of the character's turn | +2 | 100% | `Trait Censor > 0 and CultureType roman and FactionLeaderTrait Censor_Election > 0 and Trait Princeps_Senatus = 0 and Trait Roman_Provincial_Governor = 0 and Trait Restore_Former_Censor = 0 and Trait Restore_Censor = 0 an…` |
| at the start of the character's turn | +2 | 100% | `IsGeneral and Trait Restore_Former_Censor = 1 and Trait Roman_Provincial_Governor = 0` |

</details>

---

### Former Consul

Appears on every character, agents included.

**Effects:** +1 Negotiation

> This man has previously held the office of consul and, as such, he still commands much respect among his people, being capable of handling complex diplomatic matters with ease.

<details>
<summary>How it is gained — 1 trigger, agent created</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 10% | `AgentType = diplomat and Trait Patrician_Diplomat < 1 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |

</details>

---

### Former Curule Aedile

Appears on family members — generals, governors, leaders · pulls against [Curule Aedile](/Tarnholm/ris-wiki/wiki/traits-c#curule-aedile), [Praetor](/Tarnholm/ris-wiki/wiki/traits-p#praetor), Restore Former Curule Aedile · never on 21 of the cultures.

**Effects:** +1 Personal Security

> This man has held the position of Aedile.

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 3 triggers, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | +1 | 100% | `Trait Senatorial = 1 and Trait Civil_Career_Restriction > 3 and Trait Praetor = 1 and Trait Former_Curule_Aedile = 1` |
| at the start of the character's turn | +2 | 100% | `Trait Curule_Aedile > 0 and FactionLeaderTrait Aedile_Election > 0 and Trait Roman_Provincial_Governor = 0 and Trait Restore_Former_Censor = 0 and Trait Restore_Censor = 0 and Trait Restore_Proconsul = 0 and Trait Restor…` |
| at the start of the character's turn | +2 | 100% | `IsGeneral and Trait Restore_Former_Curule_Aedile = 1 and Trait Roman_Provincial_Governor = 0` |

</details>

---

### Former Dictator

Appears on family members — generals, governors, leaders · pulls against [Dictator of the Republic](/Tarnholm/ris-wiki/wiki/traits-d#dictator-of-the-republic) · never on 21 of the cultures.

**Effects:** +1 Influence

> The Senate now considers the danger over, and has asked this man to step down from the Dictatorship. He has done so but many will remember his feats to save the Republic in its time of need!

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Former Ephors

Appears on family members — generals, governors, leaders · pulls against [Ephor](/Tarnholm/ris-wiki/wiki/traits-e#ephor) · never on 14 of the cultures.

**Effects:** -2 Influence

> The man has finished his term as a member of the ephorate of Sparta. By law, he may never serve again.

<details>
<summary>Cultures that never receive it (14)</summary>

[Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian)

</details>

<details>
<summary>How it is gained — 3 triggers, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | +4 | 100% | `FactionType sparta and Trait GreekleaderSparta > 0` |
| at the start of the character's turn | +4 | 100% | `FactionType sparta and Trait GreekleaderSparta2 > 0` |
| at the start of the character's turn | +4 | 100% | `IsGeneral and FactionType sparta and Trait Ephors >= 3` |

</details>

---

### Former Mercenary Commander

Appears on family members — generals, governors, leaders · at most **20** characters may hold it.

**Effects:** +1 Command, +10 Looting

> Having returned home from his previous mercenary employment, this man is now ready for a new adventure. Thracians can be found across much of the Greek and Persian world fighting as mercenaries. Often specializing as skirmishers and light troops, they are highly sought due to their ferocity in battle, but are infamous for their love of plunder.

<details>
<summary>How it is gained — 3 triggers, when offered for adoption, lesser general offered for adoption, when offered for marriage</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for adoption | +1 | 5% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |
| lesser general offered for adoption | +1 | 5% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |
| when offered for marriage | +1 | 5% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |

</details>

---

### Former Priest of Alexandros

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence, +10 Bribe Resistance

> This man has been a priest of Alexandros, a great honour bestowed upon him by the Pharaoh. As tradition dictates, a man is the priest for only so long, so now another prominent man is priest, but this man can still use his former title in the court for his own personal interests.

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +2 | 1% | `Trait PriestOfAlexandros > 0 and FactionType ptolemaic and Trait ExPriestOfAlexandros < 1` |

</details>

---

### Former Princeps Senatus

Appears on family members — generals, governors, leaders · pulls against [Former Censor](/Tarnholm/ris-wiki/wiki/traits-f#former-censor), [Princeps Senatus](/Tarnholm/ris-wiki/wiki/traits-p#princeps-senatus), [Imperator Caesar](/Tarnholm/ris-wiki/wiki/traits-i#imperator-caesar) · never on 21 of the cultures.

**Effects:** +2 Personal Security

> This man has held the position of Princeps Senatus.

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | +2 | 100% | `Trait Princeps_Senatus > 0 and CultureType roman and Trait Roman_Provincial_Governor = 0 and Trait Restore_Former_Censor = 0 and Trait Restore_Censor = 0 and Trait Restore_Proconsul = 0 and Trait Restore_Consul = 0 and T…` |

</details>

---

### Former Quaestor

Appears on family members — generals, governors, leaders · pulls against [Quaestor](/Tarnholm/ris-wiki/wiki/traits-q#quaestor), Restore Former Quaestor, [Aedile](/Tarnholm/ris-wiki/wiki/traits-a#aedile), [Curule Aedile](/Tarnholm/ris-wiki/wiki/traits-c#curule-aedile) · never on 21 of the cultures.

**Effects:** +1 Personal Security

> Having held a magistracy as Quaestor, his influence has increased substantially, and now he has a better chance of progressing further with his political career.

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 3 triggers, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | +1 | 100% | `Trait Senatorial = 1 and Trait Civil_Career_Restriction > 3 and Trait Praetor = 1 and Trait Former_Quaestor = 1` |
| at the start of the character's turn | +2 | 100% | `Trait Quaestor > 0 and FactionLeaderTrait Quaestor_Election > 0 and Trait Roman_Provincial_Governor = 0 and Trait Restore_Former_Censor = 0 and Trait Restore_Censor = 0 and Trait Restore_Proconsul = 0 and Trait Restore_C…` |
| at the start of the character's turn | +2 | 100% | `IsGeneral and Trait Restore_Former_Quaestor = 1 and Trait Roman_Provincial_Governor = 0` |

</details>

---

### Former Slave

Appears on family members — generals, governors, leaders · at most **3** characters may hold it.

**Effects:** +2 Combat vs Free Peoples, -1 Influence

> This man was once a slave who was granted his freedom, and used his connection with the common folk to his advantage, inspiring loyalty where others could not. Now, having been adopted into a powerful Etruscan family, he has gained a measure of legitimacy. This new status solidifies his position, but old prejudices die hard with the Etruscan aristocracy.

<details>
<summary>How it is gained — 3 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 2% | `FactionType volsinii and Trait Former_Etruscan_Slave < 1` |
| when offered for adoption | +1 | 3% | `FactionType volsinii and Trait Former_Etruscan_Slave < 1` |
| lesser general offered for adoption | +1 | 15% | `FactionType volsinii and Trait Former_Etruscan_Slave < 1` |

</details>

---

### Former Tribune of the Plebs

Appears on family members — generals, governors, leaders · pulls against [Tribune of the Plebs](/Tarnholm/ris-wiki/wiki/traits-t#tribune-of-the-plebs), [Quaestor](/Tarnholm/ris-wiki/wiki/traits-q#quaestor) · never on 21 of the cultures.

**Effects:** +1 Personal Security

> This man has held the position of Tribune of the Plebs.

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | +2 | 100% | `Trait Tribune_Plebs > 0 and FactionLeaderTrait Tribune_Plebs_Election > 0 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |

</details>

---

### Fortune Seeker

Appears on family members — generals, governors, leaders · pulls against [Protector of the Frontier](/Tarnholm/ris-wiki/wiki/traits-p#protector-of-the-frontier), [Frontier Dweller](/Tarnholm/ris-wiki/wiki/traits-f#frontier-dweller), [Hero of the Frontier](/Tarnholm/ris-wiki/wiki/traits-h#hero-of-the-frontier), [Feels Neglected](/Tarnholm/ris-wiki/wiki/traits-f#feels-neglected) · at most **2** characters may hold it · never on 10 of the cultures.

**Effects:** +15 Looting

> This general fights not for the glory of his people, but for the gold coins in his purse. A man of adventure, he views distant campaigns as opportunities to fill his chest with gold, and his men’s dreams with promises of glory.

<details>
<summary>Cultures that never receive it (10)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian)

</details>

<details>
<summary>How it is gained — 4 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 15% | `Trait Political_General > 0 and DistanceCapital > 180 and Trait Frontier_Hero < 1 and Trait Unknown_Conqueror < 1 and Trait Frontier_Defender < 1 and Trait Fortune_Seeker < 1 and Trait Unknown < 1 and Trait EnemyCampCapt…` |
| at the end of the character's turn | +1 | 15% | `Trait Mercenary_Connections > 0 and DistanceCapital > 180 and Trait Frontier_Hero < 1 and Trait Unknown_Conqueror < 1 and Trait Frontier_Defender < 1 and Trait Fortune_Seeker < 1 and Trait Unknown < 1 and Trait EnemyCamp…` |
| at the end of the character's turn | +1 | 15% | `Trait BadGeneral > 1 and DistanceCapital > 180 and Trait Frontier_Hero < 1 and Trait Unknown_Conqueror < 1 and Trait Frontier_Defender < 1 and Trait Fortune_Seeker < 1 and Trait EnemyCampCaptured > 0` |
| at the end of the character's turn | +1 | 15% | `Trait Unknown < 1 and DistanceCapital > 180 and Trait Frontier_Hero < 1 and Trait Unknown_Conqueror < 1 and Trait Frontier_Defender < 1 and Trait Fortune_Seeker < 1 and Trait Greed > 0 and Trait DefCampCaptured > 0` |

</details>

---

### Founder

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence · grants the epithet _the Founder_

> This man’s claim to fame is simple: he’s the founder of his dynasty. While others may have noble blood or great achievements, he has the satisfaction of knowing that without him, there’d be no legacy at all. He reminds people of this frequently, and with good reason.

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Founder of New Carthage

Appears on family members — generals, governors, leaders · never on 18 of the cultures.

**Effects:** +1 Influence

> Tanit pane Baal and Baal Hammon be praised! \nThis man has conquered Mastia and refounded it as New Carthage, the new capital in Ispanya. The strong walls of the New City guard, without any doubt, the most magnificent palace that exists in the Mediterranean and as such, deserves to bear the name of this aristocrat. Now, all Carthaginians know about his achievement! It shall be remembered throughout all the future generations!

<details>
<summary>Cultures that never receive it (18)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 1 trigger, on capturing a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on capturing a settlement | +1 | 100% | `SettlementName Mastia and FactionType carthage and Trait MastiaConqueror < 1` |

</details>

---

### Freed from Slavery

Appears on every character, agents included · **3** levels.

| Level | At points | Effects |
|---|---:|---|
| **Freed from Slavery** | 1 | +1 Subterfuge |
| **Purchased His Freedom** | 2 | +2 Subterfuge |
| **Broke His Bonds** | 3 | +3 Subterfuge |

<details>
<summary>What the game says at each level</summary>

**Freed from Slavery** — This man was freed by his slaver, whether because of individual desire, or through templar intervention, or state-sponsorship. As a freedman, he is viewed by society as a lesser person, but having avoided the terror of dying in a mine like many other slaves, he has acquired some of the skills that are both indispensable and sometimes frowned upon by the so-called 'free men', and which make him a great agent for his people.

**Purchased His Freedom** — This man was forced by circumstance to purchase his freedom from his slaver. Though this path to freedom is viewed in a somewhat positive light by others around him, he is still burdened with the label of 'freedman'. As a freedman, he is viewed by society as a lesser person, but having avoided the terror of dying in a mine like many, many other slaves, he has acquired some of the skills that are both indispensable and sometimes frowned upon by the so-called 'free men', and which make him a great agent for his people.

**Broke His Bonds** — This man broke his bondage, and through just violence, has destroyed his chains and left his slavers in the mud after a very dire escape. Although great talk is made from old men in their slave-made robes about the human spirit and its yearning for freedom, their tune quickly changes when such a man as this walks freely. Suddenly, some people are 'naturally slaves' and some are 'naturally free'. Well, when this man used his captor's own whip to bloody the slaver's own back, nothing had ever felt as natural as that.


</details>

<details>
<summary>How it is gained — 6 triggers, agent created</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 8% | `AgentType = spy` |
| agent created | +2 | 4% | `AgentType = spy` |
| agent created | +3 | 4% | `AgentType = spy` |
| agent created | +1 | 8% | `AgentType = assassin` |
| agent created | +2 | 4% | `AgentType = assassin` |
| agent created | +3 | 4% | `AgentType = assassin` |

</details>

---

### Freed from Slavery (Thracian Freedman)

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Thracian Slave Trader](/Tarnholm/ris-wiki/wiki/traits-t#thracian-slave-trader) · at most **8** characters may hold it · cannot fall back below level 4 · never on 14 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Freed from Slavery** | 1 | -2 Influence, +1 Management |
| **Purchased His Freedom** | 2 | -1 Influence, +2 Management, +10 Tax Collection |
| **Broke His Bonds** | 3 | -2 Influence, -4 Mining, +2 Infantry Command, -2 Squalor, +2 Ambush |

<details>
<summary>What the game says at each level</summary>

**Freed from Slavery** — This man was freed by his slaver, whether because of individual desire, or through templar intervention, or state-sponsorship. As a freedman, he is viewed by society as a lesser person, but having avoided the terror of dying in a mine like many, many other slaves, he has acquired some of the skills that are both indispensable and sometimes frowned upon by the so-called 'free men'.

**Purchased His Freedom** — This man was forced by circumstance to purchase his freedom from his slaver. Though this path to freedom is viewed in a somewhat positive light by others around him, he is still burdened with the label of 'freedman'. As a freedman, he is viewed by society as a lesser person, but having avoided the terror of dying in a mine like many, many other slaves, he has acquired some of the skills that are both indispensable and sometimes frowned upon by the so-called 'free men'. His skills in financial management are a boon, and his ability to make money despite the circumstances will prove useful to any partners he associates with. Perhaps he is destined to become one of the many famously wealthy freedmen whose name will be remembered centuries on.

**Broke His Bonds** — This man broke his bondage, and through just violence, has destroyed his chains and left his slavers in the mud after a very dire escape. Although great talk is made from old men in their slave-made robes about the human spirit and its yearning for freedom, their tune quickly changes when such a man as this walks freely. Suddenly, some people are 'naturally slaves' and some are 'naturally free'. Well, when this man used his captor's own whip to bloody the slaver's own back, nothing that had ever felt as natural as that.


</details>

<details>
<summary>Cultures that never receive it (14)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 9 triggers, when offered for adoption, lesser general offered for adoption, when offered for marriage</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for adoption | +1 | 5% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |
| when offered for adoption | +2 | 5% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |
| when offered for adoption | +3 | 5% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |
| lesser general offered for adoption | +1 | 5% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |
| lesser general offered for adoption | +2 | 10% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |
| lesser general offered for adoption | +3 | 5% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |
| when offered for marriage | +1 | 5% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |
| when offered for marriage | +2 | 10% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |
| when offered for marriage | +3 | 5% | `( FactionType odrysians or FactionType paeonia or FactionType tylis or FactionType bessi or FactionType cabyle or FactionType asti or FactionType triballi or FactionType dentheletae or FactionType maedi ) and FactionLead…` |

</details>

---

### Fresh Foraging

Appears on family members — generals, governors, leaders · **3** levels · pulls against Reset · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Fresh Foraging** | 1 | no stat effects |
| **Scarce Foraging** | 2 | no stat effects |
| **Depleted Foraging** | 3 | -1 Troop Morale |

<details>
<summary>What the game says at each level</summary>

**Fresh Foraging** — The army has started to forage the surrounding lands and the general doesn’t need to worry about supplies yet, as the troops are picking berries, roasting whatever wild animals they find, and 'borrowing' food from local farms.

**Scarce Foraging** — The army has scouted the land for provisions, sparing their own wagons for future need. However, signs of shortage are beginning to show, and the men are finding it increasingly difficult to gather enough food.

**Depleted Foraging** — Either due to the winter season or the army needs, the once-rich fields and forests of this land have been stripped bare.


</details>

<details>
<summary>How it is gained — 11 triggers, character selected, at the end of the character's turn, ending a turn in a settlement, at the start of the character's turn (5 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| character selected | +2 | 100% | `IsGeneral and Trait Foraging < 1 and Trait Winter_Campaigning > 0 and InEnemyLands and not AtSea and CharacterIsLocal` |
| character selected | +1 | 60% | `IsGeneral and Trait Foraging < 1 and Trait Winter_Campaigning > 0 and InEnemyLands and not AtSea and CharacterIsLocal` |
| character selected | +1 | 100% | `IsGeneral and Trait Foraging < 1 and Trait Winter_Campaigning < 1 and InEnemyLands and not AtSea and CharacterIsLocal` |
| at the end of the character's turn | +1 | 100% | `IsGeneral and CharacterIsLocal and not AtSea and Trait Foraging < 3 and InEnemyLands` |
| at the end of the character's turn | +1 | 50% | `IsGeneral and CharacterIsLocal and not AtSea and Trait Winter_Campaigning > 0 and Trait Foraging < 3 and InEnemyLands` |
| at the end of the character's turn | +1 | 100% | `EndedInEnemyZOC and Trait Foraging > 0 and Trait Foraging < 3 and not IsBesieging` |
| ending a turn in a settlement | loses1 | 100% | `Trait Foraging = 1` |
| ending a turn in a settlement | loses2 | 100% | `Trait Foraging = 2` |
| ending a turn in a settlement | loses3 | 100% | `Trait Foraging = 3` |
| at the start of the character's turn | loses1 | 100% | `Trait Foraging = 2 and Trait Spring_Campaigning = 1` |
| at the start of the character's turn | loses1 | 100% | `Trait Foraging = 3 and Trait Spring_Campaigning = 1` |

</details>

---

### Fresh Recruit

Appears on every character, agents included · **7** levels.

| Level | At points | Effects |
|---|---:|---|
| **Fresh Recruit** | 1 | +2 Movement Points, -1 Personal Security |
| **Trained Agent** | 4 | +4 Movement Points |
| **Experienced Agent** | 6 | +1 Line of Sight, +6 Movement Points, +1 Personal Security |
| **Veteran Agent** | 10 | +2 Line of Sight, +5 Movement Points, +2 Personal Security |
| **Sly Veteran** | 15 | +1 Subterfuge, +2 Line of Sight, +3 Movement Points, +3 Personal Security |
| **Old fox** | 25 | +2 Subterfuge, +3 Line of Sight, +4 Personal Security |
| **Grandmaster of Intrigue** | 35 | +3 Subterfuge, +4 Line of Sight, +5 Personal Security |

<details>
<summary>What the game says at each level</summary>

**Fresh Recruit** — Fresh off the farm and barely able to tie his sandals before being enlisted into your service, this man is full of ambition. Two paths for advancement lie before him: in the field, where survival of the fittest is the only law, or inside a city where he can improve his skills in relative safety. The former provides the most opportunites, but the latter offers slow and secure advancement, to a point.

**Trained Agent** — No longer unexperienced and clumsy, this man has learned that survival in his line of work requires more strategy than enthusiasm. Now, he’s ready to face the world, though he occasionally looks back at his past and wonders if life behind a desk was such a bad idea after all.

**Experienced Agent** — This man has lived through his fair share of close calls and narrow escapes. The lessons of his training are still fresh in his mind, but now he knows when to hold his ground and when to leave quietly under the cover of night.

**Veteran Agent** — Years of service have left their mark, on both his body and his mind. Cunning, strategy, and a few clever tricks have kept him alive this long. Now a veteran, he knows that patience often wins the day, and sometimes, a dagger in the dark speaks louder than words.

**Sly Veteran** — By now, this man has mastered the art of deception. Whether it's infiltrating enemy cities or causing unrest, nothing surprises him anymore. He moves with purpose, preferring to set traps rather than fall into them. Beware those who underestimate this sly old fox.

**Old fox** — This man has seen it all. He survived ambushes, outwitted generals, and slipped through the fingers of death more times than he can count. His skills in manipulation, sabotage, and deceit have become second nature, and nothing truly surprises him anymore.

**Grandmaster of Intrigue** — This man has reached a level where his very presence instills fear. His name is whispered in dark alleys, and rumors of his feats are mentioned in legends. Kingdoms have risen and fallen by his hand, though only a few know his name.


</details>

<details>
<summary>How it is gained — 29 triggers, agent created, ending a turn in a settlement, at the end of the character's turn, assassination mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 100% | `not FactionType slave and AgentType = spy` |
| agent created | +1 | 100% | `not FactionType slave and AgentType = assassin` |
| ending a turn in a settlement | +1 | 50% | `Trait AgentTraining = 1 and RemainingMPPercentage = 100 and SettlementBuildingExists = forum and Trait NaturalSpySkill < 2 and Trait AgentTraining < 3` |
| ending a turn in a settlement | +1 | 75% | `Trait AgentTraining = 1 and RemainingMPPercentage = 100 and SettlementBuildingExists = great_forum and Trait NaturalSpySkill < 2 and Trait AgentTraining < 2` |
| ending a turn in a settlement | +1 | 100% | `Trait AgentTraining = 1 and RemainingMPPercentage = 100 and SettlementBuildingExists = curia and Trait NaturalSpySkill < 2 and Trait AgentTraining < 2` |
| ending a turn in a settlement | +1 | 75% | `Trait AgentTraining < 5 and RemainingMPPercentage = 100 and SettlementBuildingExists = forum and Trait NaturalSpySkill = 2` |
| ending a turn in a settlement | +1 | 10% | `Trait AgentTraining < 5 and RemainingMPPercentage = 100 and SettlementBuildingExists = great_forum and Trait NaturalSpySkill = 2` |
| ending a turn in a settlement | +1 | 10% | `Trait AgentTraining < 6 and RemainingMPPercentage = 100 and SettlementBuildingExists = curia and Trait NaturalSpySkill = 2` |
| ending a turn in a settlement | +1 | 100% | `Trait AgentTraining < 6 and RemainingMPPercentage = 100 and SettlementBuildingExists = forum and Trait NaturalSpySkill = 3` |
| ending a turn in a settlement | +1 | 10% | `Trait AgentTraining < 6 and RemainingMPPercentage = 100 and SettlementBuildingExists = great_forum and Trait NaturalSpySkill = 3` |
| ending a turn in a settlement | +1 | 15% | `Trait AgentTraining < 6 and RemainingMPPercentage = 100 and SettlementBuildingExists = curia and Trait NaturalSpySkill = 3` |
| ending a turn in a settlement | +1 | 1% | `Trait AgentTraining < 6 and RemainingMPPercentage = 100 and SettlementBuildingExists >= market and Trait SpyIntelligence > 0` |
| at the end of the character's turn | +4 | 100% | `Trait AgentTraining = 1 and Trait GoodSpy > 0 and Trait AgentTraining < 2` |
| ending a turn in a settlement | +1 | 50% | `Trait AgentTraining = 1 and RemainingMPPercentage = 100 and SettlementBuildingExists = forum and Trait NaturalAssassinSkill < 2 and Trait AgentTraining < 2` |
| ending a turn in a settlement | +1 | 75% | `Trait AgentTraining = 1 and RemainingMPPercentage = 100 and SettlementBuildingExists = great_forum and Trait NaturalAssassinSkill < 2 and Trait AgentTraining < 2` |
| ending a turn in a settlement | +1 | 100% | `Trait AgentTraining = 1 and RemainingMPPercentage = 100 and SettlementBuildingExists = curia and Trait NaturalAssassinSkill < 2 and Trait AgentTraining < 2` |
| ending a turn in a settlement | +1 | 75% | `Trait AgentTraining = 1 and RemainingMPPercentage = 100 and SettlementBuildingExists = forum and Trait NaturalAssassinSkill = 2 and Trait AgentTraining < 2` |
| ending a turn in a settlement | +1 | 100% | `Trait AgentTraining = 1 and RemainingMPPercentage = 100 and SettlementBuildingExists = great_forum and Trait NaturalAssassinSkill = 2 and Trait AgentTraining < 2` |
| ending a turn in a settlement | +1 | 10% | `Trait AgentTraining < 6 and RemainingMPPercentage = 100 and SettlementBuildingExists = curia and Trait NaturalAssassinSkill = 2` |
| ending a turn in a settlement | +1 | 10% | `Trait AgentTraining < 6 and RemainingMPPercentage = 100 and SettlementBuildingExists = forum and Trait NaturalAssassinSkill = 3` |
| ending a turn in a settlement | +1 | 10% | `Trait AgentTraining < 6 and RemainingMPPercentage = 100 and SettlementBuildingExists = great_forum and Trait NaturalAssassinSkill = 3` |
| ending a turn in a settlement | +1 | 15% | `Trait AgentTraining < 6 and RemainingMPPercentage = 100 and SettlementBuildingExists = curia and Trait NaturalAssassinSkill = 3` |
| at the end of the character's turn | +4 | 100% | `Trait AgentTraining = 1 and Trait GoodAssassin > 0` |
| assassination mission | +3 | 100% | `MissionSucceeded and Trait AgentTraining = 1` |
| assassination mission | +1 | 70% | `MissionSucceeded and Trait AgentTraining > 1 and Trait AgentTraining < 7` |
| spy mission | +3 | 100% | `MissionSuccessLevel = partly_successful and Trait AgentTraining = 1` |
| spy mission | +3 | 100% | `MissionSuccessLevel = highly_successful and Trait AgentTraining = 1` |
| spy mission | +1 | 100% | `MissionSuccessLevel = highly_successful and Trait AgentTraining < 7` |
| spy mission | +1 | 100% | `MissionSuccessLevel = partly_successful and Trait AgentTraining < 7` |

</details>

---

### Fretus

Appears on family members — generals, governors, leaders · **3** levels · at most **10** characters may hold it.

| Level | At points | Effects |
|---|---:|---|
| **Fretus** | 1 | +1 Law |
| **Fidens** | 2 | +1 Influence |
| **Confidens** | 3 | +1 Influence, +1 Law |

<details>
<summary>What the game says at each level</summary>

**Fretus** — Requested that a personal enemy be a judge in a case against him and, of course, still won the case.

**Fidens** — At a young age, publicly promised the populace victory against a hated enemy and made good on it!

**Confidens** — While besieging a city, petitioners asked him to judge a case, but he told them he would hear them the next day at a temple *inside* the city. He took the city in the morning and heard their case there that afternoon.


</details>

<details>
<summary>How it is gained — 4 triggers, ending a turn in a settlement, after a battle, on capturing a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 5% | `Trait Temperament > 3 and Trait NaturalCharisma > 3 and Trait Confidens < 1 and RemainingMPPercentage > 75 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |
| after a battle | +1 | 50% | `Trait Confidens = 1 and Trait TurnsAlive < 3 and WonBattle` |
| on capturing a settlement | +2 | 10% | `Trait Confidens = 1` |
| on capturing a settlement | +1 | 10% | `Trait Confidens = 2` |

</details>

---

### Frontier Dweller

Appears on family members — generals, governors, leaders · pulls against [Fortune Seeker](/Tarnholm/ris-wiki/wiki/traits-f#fortune-seeker), [Protector of the Frontier](/Tarnholm/ris-wiki/wiki/traits-p#protector-of-the-frontier), [Hero of the Frontier](/Tarnholm/ris-wiki/wiki/traits-h#hero-of-the-frontier), [Feels Neglected](/Tarnholm/ris-wiki/wiki/traits-f#feels-neglected) · at most **2** characters may hold it · never on 10 of the cultures.

**Effects:** +10 Looting, +1 Influence

> This general has gone where no civilized man has gone before, and has grown accustomed to serving his military duties on the boundaries of civilization. He is more adept at dealing with barbarians and nomadic peoples and is familiar with their weapons and tactics.

<details>
<summary>Cultures that never receive it (10)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian)

</details>

<details>
<summary>How it is gained — 3 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 15% | `Trait Unknown < 1 and DistanceCapital > 180 and Trait Frontier_Hero < 1 and Trait Unknown_Conqueror < 1 and Trait Frontier_Defender < 1 and Trait Fortune_Seeker < 1 and Trait BadGeneral < 1 and Trait CombatCasualties > 0` |
| at the end of the character's turn | +1 | 15% | `Trait Unknown < 1 and DistanceCapital > 180 and Trait Frontier_Hero < 1 and Trait Unknown_Conqueror < 1 and Trait Frontier_Defender < 1 and Trait Fortune_Seeker < 1 and Trait BadGeneral < 1 and Trait EnemyCampCaptured > …` |
| at the end of the character's turn | +1 | 15% | `Trait Unknown < 1 and DistanceCapital > 180 and Trait Frontier_Hero < 1 and Trait Unknown_Conqueror < 1 and Trait Frontier_Defender < 1 and Trait Fortune_Seeker < 1 and Trait BadGeneral < 1 and Trait DefCampCaptured > 0` |

</details>

---

### Frugal

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Mildly Extravagant](/Tarnholm/ris-wiki/wiki/traits-m#mildly-extravagant), [Lover of Beauty](/Tarnholm/ris-wiki/wiki/traits-l#lover-of-beauty) · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Frugal** | 1 | +5 Construction, +5 Tax Collection, +1 Squalor |
| **Downright Miserly** | 3 | +10 Construction, +10 Tax Collection, +2 Squalor, -1 Troop Morale |
| **Cheapskate** | 5 | +15 Construction, +15 Tax Collection, +3 Squalor, -1 Influence, -2 Troop Morale |

<details>
<summary>What the game says at each level</summary>

**Frugal** — This man is convinced that every coin not spent is a coin well saved. His definition of “waste” includes most things that bring joy, comfort, or basic decency.

**Downright Miserly** — This man is famous for his tight grip on his purse. His soldiers are equipped with barely more than the essentials, but usually march with holes in their boots, and his banquets are as sparse as his spending. While he manages to save the treasury some coin, his troops often grumble about their worn cloaks and rationed wine. His frugality is also an annoyance for the merchants who get tired of his habit of discussing every deal to the last detail, even the price of bread.

**Cheapskate** — Spending money causes this man terrible pain. Every coin that leaves his coffers feels like a personal betrayal. His obsession with saving money has earned him a reputation as a miser. From cutting corners on troop rations to insisting on repairing old, broken armor instead of buying new, and the troops have begun to wonder if they’re the real victims of his savings plan.


</details>

<details>
<summary>How it is gained — 4 triggers, ending a turn in a settlement, on coming of age, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `RemainingMPPercentage = 100 and SettlementBuildingExists >= forum and RandomPercent < 20` |
| on coming of age | +1 | 10% | `FatherTrait ExpensiveTastes >= 1` |
| on coming of age | +1 | 3% | always |
| at the end of the character's turn | +1 | 1% | `Trait Cheapskate >= 1` |

</details>

---

### Frugal Patron

Appears on family members — generals, governors, leaders.

**Effects:** -2 Influence, +1 Management

> This man supported a more restrained festival of Artemis Potamia and Soteria in Syrakousai. While the treasury profits from his frugality, his public influence has suffered among the citizens who expected a great display of his royal power.

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 100% | `Trait Neglects_Artemis = 1` |

</details>

---

### Frugal Patron (Ptolemaieia Frugal)

Appears on family members — generals, governors, leaders.

**Effects:** -1 Influence, +1 Management

> This man supported a more restrained Ptolemaieia festival to preserve state treasury funds. While the treasury profits from his frugality, his public influence has suffered among the citizens who expected a great display of his royal power.

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 100% | `Trait Ptolemaieia_Frugal = 1` |

</details>

---

### Fruitful

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Weak-chinned](/Tarnholm/ris-wiki/wiki/traits-w#weak-chinned), [Flaccid](/Tarnholm/ris-wiki/wiki/traits-f#flaccid) · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Fruitful** | 1 | +1 Fertility |
| **Fertile** | 2 | +2 Fertility |
| **Prolific** | 4 | +3 Fertility |

<details>
<summary>What the game says at each level</summary>

**Fruitful** — This man has been particularly blessed in the matter of offspring, and while it's said that a quiet family life is a virtue, one suspects he's been a little too productive behind closed doors.

**Fertile** — This man has not only been successful in politics but also in other, more private matters. His household is beaming with life, proving that he takes the phrase 'expand your influence' quite literally.

**Prolific** — This man’s legacy is assured, not through his political decisions, but through his considerable number of descendants. At this point, it’s less a family and more an army of relatives. His fertility is the envy of many, though one suspects he might have lost count of his offspring by now.


</details>

Retinue whose arrival is tied to this trait: [Priest of Adonis](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Ceres](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Ditagoia](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Nantosuelta](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Sandaramet](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Spenta Armaiti](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Freyja](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Hebe](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Isis](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Kotys](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Persephone](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods).

<details>
<summary>How it is gained — 6 triggers, ending a turn in a settlement, on coming of age, on marriage</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 5% | `RemainingMPPercentage = 100 and SettlementBuildingExists >= hospital_2` |
| ending a turn in a settlement | +1 | 1% | `RemainingMPPercentage = 100 and SettlementBuildingExists >= hospital_1 and RandomPercent < 40` |
| on coming of age | +1 | 2% | `Trait NaturalEnergy > 2` |
| on coming of age | +1 | 50% | `Trait Fertile >= 1` |
| on coming of age | +1 | 50% | `Trait Fertile >= 2` |
| on marriage | +1 | 4% | always |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
