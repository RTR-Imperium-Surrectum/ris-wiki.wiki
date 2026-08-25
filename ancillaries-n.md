# Retinue — N

[← all retinue](/Tarnholm/ris-wiki/wiki/ancillaries) · [all traits](/Tarnholm/ris-wiki/wiki/traits) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

**18** retinue members whose name begins with **N**.
[A](/Tarnholm/ris-wiki/wiki/ancillaries-a) · [B](/Tarnholm/ris-wiki/wiki/ancillaries-b) · [C](/Tarnholm/ris-wiki/wiki/ancillaries-c) · [D](/Tarnholm/ris-wiki/wiki/ancillaries-d) · [E](/Tarnholm/ris-wiki/wiki/ancillaries-e) · [F](/Tarnholm/ris-wiki/wiki/ancillaries-f) · [G](/Tarnholm/ris-wiki/wiki/ancillaries-g) · [H](/Tarnholm/ris-wiki/wiki/ancillaries-h) · [I](/Tarnholm/ris-wiki/wiki/ancillaries-i) · [J](/Tarnholm/ris-wiki/wiki/ancillaries-j) · [K](/Tarnholm/ris-wiki/wiki/ancillaries-k) · [L](/Tarnholm/ris-wiki/wiki/ancillaries-l) · [M](/Tarnholm/ris-wiki/wiki/ancillaries-m) · **N** · [O](/Tarnholm/ris-wiki/wiki/ancillaries-o) · [P](/Tarnholm/ris-wiki/wiki/ancillaries-p) · [Q](/Tarnholm/ris-wiki/wiki/ancillaries-q) · [R](/Tarnholm/ris-wiki/wiki/ancillaries-r) · [S](/Tarnholm/ris-wiki/wiki/ancillaries-s) · [T](/Tarnholm/ris-wiki/wiki/ancillaries-t) · [U](/Tarnholm/ris-wiki/wiki/ancillaries-u) · [V](/Tarnholm/ris-wiki/wiki/ancillaries-v) · [W](/Tarnholm/ris-wiki/wiki/ancillaries-w) · [X](/Tarnholm/ris-wiki/wiki/ancillaries-x) · [Y](/Tarnholm/ris-wiki/wiki/ancillaries-y) · [Z](/Tarnholm/ris-wiki/wiki/ancillaries-z)

### Natural Philosopher

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/philosopher.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 14 of the cultures.

**Effects:** +1 Management, +10 Construction, -1 Command

> Natural curiosity about how the world works can often be of great use to a patron.

Acquisition is tied to traits: [Understands Natural Philosophy](/Tarnholm/ris-wiki/wiki/traits-u#understands-natural-philosophy), [Cultured](/Tarnholm/ris-wiki/wiki/traits-c#cultured).

<details>
<summary>Cultures that never receive it (14)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 3% | `IsGeneral and RemainingMPPercentage = 100 and SettlementBuildingExists = ludus_magnus and Trait NaturalPhilosophySkill >= 1` |
| ending a turn in a settlement | 3% | `IsGeneral and RemainingMPPercentage = 100 and SettlementBuildingExists = ludus_magnus and Trait Scholarly >= 3` |

</details>

---

### Naval Blockade Expert

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/grizzled_veteran_two.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Seamaster](/Tarnholm/ris-wiki/wiki/ancillaries-s#seamaster).

**Effects:** +1 Command

> This man is considered an expert in blockading ports and keeping cities out of food. The local fishermen and merchants have grown to hate the sight of his fleet just as much.

Acquisition is tied to the trait: [Junior Admiral](/Tarnholm/ris-wiki/wiki/traits-admirals#junior-admiral).

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 2% | `AgentType = admiral and Trait AdmiralExperience > 3 and EndedInEnemyZOC` |

</details>

---

### Naval Infantry Officer

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/grizzled_veteran_two.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Crew Specialist](/Tarnholm/ris-wiki/wiki/ancillaries-c#crew-specialist).

**Effects:** +1 Command

> The professional in charge of the naval infantry in this fleet. He coordinates and personally leads boarding actions against key enemy vessels.

Acquisition is tied to the trait: [Junior Admiral](/Tarnholm/ris-wiki/wiki/traits-admirals#junior-admiral).

<details>
<summary>How it is gained — 1 trigger, after a battle</summary>

| When | Chance | Conditions |
|---|---:|---|
| after a battle | 5% | `AgentType = admiral and WonBattle and Trait AdmiralExperience > 2` |

</details>

---

### Navigator

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/grizzled_veteran_three.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Navigator](/Tarnholm/ris-wiki/wiki/ancillaries-n#navigator-navigator2), [Crew Specialist](/Tarnholm/ris-wiki/wiki/ancillaries-c#crew-specialist) · never for 7 of the cultures.

**Effects:** +1 Command, +1 Line of Sight

> To know the seas, the tides and the stars takes years. To know them well can take a lifetime.

Acquisition is tied to the trait: [Junior Admiral](/Tarnholm/ris-wiki/wiki/traits-admirals#junior-admiral).

<details>
<summary>Cultures that never receive it (7)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn, new admiral created</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 5% | `RemainingMPPercentage < 40 and Trait AdmiralExperience > 3 and IsAdmiral` |
| new admiral created | 1% | `SettlementBuildingExists >= awesome_temple` |

</details>

---

### Navigator (Navigator2)

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/bodyguard.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Navigator](/Tarnholm/ris-wiki/wiki/ancillaries-n#navigator), [Crew Specialist](/Tarnholm/ris-wiki/wiki/ancillaries-c#crew-specialist) · never for 7 of the cultures.

**Effects:** +1 Command, +1 Line of Sight

> This navigator scouts far horizons before others even notice the waves, he knows every rock, cove, and beach as if he'd spent his youth mapping them. In truth, he probably has.

Acquisition is tied to the trait: [Junior Admiral](/Tarnholm/ris-wiki/wiki/traits-admirals#junior-admiral).

<details>
<summary>Cultures that never receive it (7)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 5% | `RemainingMPPercentage < 40 and Trait AdmiralExperience > 3 and IsAdmiral` |

</details>

---

### Necromancer

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/hooded_figure_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Master of Assassins](/Tarnholm/ris-wiki/wiki/ancillaries-m#master-of-assassins), [Mysterious “Physician”](/Tarnholm/ris-wiki/wiki/ancillaries-m#mysterious-physician) · never for 3 of the cultures.

**Effects:** +4 Unrest, +2 Personal Security, +2 Public Security, -1 Loyalty

> This man is a black magic user who has contacted and forced lost souls to work for his unscrupulous plans. Perhaps he may serve a purpose.

<details>
<summary>Cultures that never receive it (3)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

_No trigger in the file grants this — it comes from the campaign script or an event, and is listed here because the game still shows it when it arrives._

---

### Negotiator

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/architect.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Senior Envoy](/Tarnholm/ris-wiki/wiki/ancillaries-s#senior-envoy), [Civilized Emissary](/Tarnholm/ris-wiki/wiki/ancillaries-c#civilized-emissary) · never for 9 of the cultures.

**Effects:** +10 Trading

> This skilled negotiator can turn a bad deal into a good one and a good deal into an excellent one. With him at your side, you’ll never leave the negotiation table empty-handed.

<details>
<summary>Cultures that never receive it (9)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 2% | `RemainingMPPercentage = 100 and SettlementBuildingExists >= forum and not FactionType antigonid and not FactionType greeks and not FactionType sparta and not FactionType pergamon` |

</details>

---

### Networker

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/effete_man_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 7 of the cultures.

**Effects:** +1 Subterfuge

> "Who would suspect such a man...!"

<details>
<summary>Cultures that never receive it (7)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 1 trigger, assassination mission</summary>

| When | Chance | Conditions |
|---|---:|---|
| assassination mission | 9% | `MissionSucceeded and AgentType = assassin` |

</details>

---

### Nicander

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/older_man_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never for 16 of the cultures.

**Effects:** +2 Fertility, +2 Health, +20 Battle Surgery

> A learned Physician and wise Priest of Apollo. He has great knowledge of the body, poisons and much of the world we inhabit. His poem on "Antidotes to the Bites of Wild Creatures" is rather dull though.

Acquisition is tied to traits: [Healthy](/Tarnholm/ris-wiki/wiki/traits-h#healthy), [Rational Beliefs](/Tarnholm/ris-wiki/wiki/traits-r#rational-beliefs), [Faithless](/Tarnholm/ris-wiki/wiki/traits-f#faithless), [Irreverent](/Tarnholm/ris-wiki/wiki/traits-i#irreverent).

<details>
<summary>Cultures that never receive it (16)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 20% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= hospital_2 and I_TurnNumber >=  220 and I_TurnNumber <=  320 and Trait HaleAndHearty >= 1 and not Trait PublicAtheism >= 1 and not Trait P…` |
| at the end of the character's turn | 20% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= hospital_2 and I_TurnNumber >=  220 and I_TurnNumber <=  320 and Trait HaleAndHearty >= 1 and not Trait PublicAtheism >= 1 and not Trait P…` |

</details>

---

### Noble Steed

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/horse_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Trusty Steed](/Tarnholm/ris-wiki/wiki/ancillaries-t#trusty-steed), [Senatorial Horse](/Tarnholm/ris-wiki/wiki/ancillaries-s#senatorial-horse), [Eqvvs Pvblicvs](/Tarnholm/ris-wiki/wiki/ancillaries-e#eqvvs-pvblicvs).

**Effects:** +1 Cavalry Command, -1 Infantry Command, +1 Influence

> "Did you hear that? He called me a noble steed! I'm a steed!" Such a noble mount is an inspiration!

Acquisition is tied to the trait: [Skilled Cavalry Commander](/Tarnholm/ris-wiki/wiki/traits-s#skilled-cavalry-commander).

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `IsGeneral and RemainingMPPercentage = 100 and Trait GoodCavalryGeneral > 1` |

</details>

---

### Nomad Turncoat

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/young_hun_warrior_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 1 of the cultures.

**Effects:** +1 Combat vs Scythian

> Some men are willing to turn against their own kind for all sorts of reasons.

<details>
<summary>Cultures that never receive it (1)</summary>

[Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 1 trigger, after a battle</summary>

| When | Chance | Conditions |
|---|---:|---|
| after a battle | 8% | `WonBattle and PercentageEnemyKilled >= 40 and GeneralFoughtCulture scythian and IsGeneral` |

</details>

---

### Nomarch

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/sophist.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch-nomarch2), [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch-nomarch3), [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch-nomarch4) · never for 17 of the cultures.

**Effects:** +1 Management, +1 Negotiation

> Nomarch is an appointed governor who holds authority over the administrative division called the "Nome" in Ptolemaic Egypt.

Acquisition is tied to the trait: [Rebellious](/Tarnholm/ris-wiki/wiki/traits-r#rebellious).

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 10% | `FactionType ptolemaic and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Management > 2 and I_NumberOfSettlements ptolemaic > 15 and not FactionwideAncillaryExists Nomarch1 and Trait LoyaltyLevel >…` |

</details>

---

### Nomarch (Nomarch2)

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/sophist.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch), [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch-nomarch3), [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch-nomarch4) · never for 17 of the cultures.

**Effects:** +1 Management, +1 Negotiation

> Nomarch is an appointed governor who holds authority over the administrative division called the "Nome" in Ptolemaic Egypt.

Acquisition is tied to the trait: [Rebellious](/Tarnholm/ris-wiki/wiki/traits-r#rebellious).

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 40% | `FactionType ptolemaic and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Management > 2 and I_NumberOfSettlements ptolemaic > 30 and not FactionwideAncillaryExists Nomarch2 and Trait LoyaltyLevel >…` |

</details>

---

### Nomarch (Nomarch3)

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/sophist.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch-nomarch2), [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch), [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch-nomarch4) · never for 17 of the cultures.

**Effects:** +1 Management, +1 Negotiation

> Nomarch is an appointed governor who holds authority over the administrative division called the "Nome" in Ptolemaic Egypt.

Acquisition is tied to the trait: [Rebellious](/Tarnholm/ris-wiki/wiki/traits-r#rebellious).

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 10% | `FactionType ptolemaic and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Management > 2 and I_NumberOfSettlements ptolemaic > 45 and not FactionwideAncillaryExists Nomarch3 and Trait LoyaltyLevel >…` |

</details>

---

### Nomarch (Nomarch4)

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/sophist.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch-nomarch2), [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch-nomarch3), [Nomarch](/Tarnholm/ris-wiki/wiki/ancillaries-n#nomarch) · never for 17 of the cultures.

**Effects:** +1 Management, +1 Negotiation

> Nomarch is an appointed governor who holds authority over the administrative division called the "Nome" in Ptolemaic Egypt.

Acquisition is tied to the trait: [Rebellious](/Tarnholm/ris-wiki/wiki/traits-r#rebellious).

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 10% | `FactionType ptolemaic and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Management > 2 and I_NumberOfSettlements ptolemaic > 60 and not FactionwideAncillaryExists Nomarch4 and Trait LoyaltyLevel >…` |

</details>

---

### Nosy Mother

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/mad_woman_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Overbearing Mother](/Tarnholm/ris-wiki/wiki/ancillaries-o#overbearing-mother), [Elderly Spinster "Aunt"](/Tarnholm/ris-wiki/wiki/ancillaries-e#elderly-spinster-aunt) · never for 15 of the cultures.

**Effects:** -1 Influence

> When there's a spy in the household, it's hard to keep any secrets. Especially when that spy is Mother.

Acquisition is tied to the trait: [Strict Governor](/Tarnholm/ris-wiki/wiki/traits-s#strict-governor).

<details>
<summary>Cultures that never receive it (15)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 1 trigger, on coming of age</summary>

| When | Chance | Conditions |
|---|---:|---|
| on coming of age | 3% | `FatherTrait Authoritarian >= 1` |

</details>

---

### Numidian Prince

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/numidiannoble.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Massaesylian Noble](/Tarnholm/ris-wiki/wiki/ancillaries-m#massaesylian-noble), [Sacred Band Captain](/Tarnholm/ris-wiki/wiki/ancillaries-s#sacred-band-captain), [Massylian Noble](/Tarnholm/ris-wiki/wiki/ancillaries-m#massylian-noble) · never for 18 of the cultures.

**Effects:** +1 Cavalry Command, +1 Influence

> This Numidian prince has arrived with his cavalry, a force that can defeat almost anything. He’s spent his life commanding men on horseback and is exactly who you need on your side.

Acquisition is tied to traits: [Libyan Culture](/Tarnholm/ris-wiki/wiki/traits-l#libyan-culture), [Skilled Cavalry Commander](/Tarnholm/ris-wiki/wiki/traits-s#skilled-cavalry-commander).

<details>
<summary>Cultures that never receive it (18)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 2 triggers, when a unit is trained in the governed city</summary>

| When | Chance | Conditions |
|---|---:|---|
| when a unit is trained in the governed city | 1% | `TrainedUnitCategory cavalry and Trait BeingLibyan >= 1 and IsFromFaction fgroup_carthaginian and IsGeneral` |
| when a unit is trained in the governed city | 2% | `TrainedUnitCategory cavalry and Trait GoodCavalryGeneral >= 1 and IsFromFaction fgroup_carthaginian and IsGeneral` |

</details>

---

### Numismatist

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/freedman_servant_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 5 of the cultures.

**Effects:** +10 Trading

> Coinage carries the symbols and the names of the powerful. No man can buy or sell without realising who his overlord is.

Acquisition is tied to traits: [Mints New Coins](/Tarnholm/ris-wiki/wiki/traits-m#mints-new-coins), [Educated in Carthage](/Tarnholm/ris-wiki/wiki/traits-e#educated-in-carthage), [Apprentice Trader](/Tarnholm/ris-wiki/wiki/traits-a#apprentice-trader), NaturalIntelligence.

<details>
<summary>Cultures that never receive it (5)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 6 triggers, ending a turn in a settlement, on coming of age</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait NaturalIntelligence >= 4 and RemainingMPPercentage = 100 and SettlementBuildingExists >= great_forum and Trait GoodTrader >= 2` |
| ending a turn in a settlement | 1% | `Trait Barbarian_Mints = 1 and RemainingMPPercentage = 100 and SettlementBuildingExists >= great_forum and Trait NaturalIntelligence >= 4` |
| ending a turn in a settlement | 1% | `Trait NaturalIntelligence >= 3 and RemainingMPPercentage = 100 and SettlementBuildingExists >= large_treasury` |
| ending a turn in a settlement | 1% | `Trait NaturalIntelligence >= 3 and RemainingMPPercentage = 100 and SettlementBuildingExists = centralized_mint` |
| ending a turn in a settlement | 2% | `IsGeneral and RemainingMPPercentage = 100 and SettlementBuildingExists >= large_treasury and SettlementBuildingExists >= forum and RandomPercent < 10` |
| on coming of age | 10% | `Trait CarthageEducation = 1 and RandomPercent < 10` |

</details>

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
