# Agent traits

[← all traits](/Tarnholm/ris-wiki/wiki/traits) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

**63** traits that appear only on diplomats, spies and assassins — the skill ladders
and habits of the characters who work alone. Traits open to every character type,
agents included, are in the main dictionary.

### Admirable Wife

Appears on diplomats · at most **3** characters may hold it.

**Effects:** no stat effects

> This man's wife is considered upright, and a good example of what feminine behaviour should be.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 3% | `AgentType = diplomat and Trait DiplomatWife > 0 and Trait Manipulative_Wife < 1 and Trait WifeDiedA < 1 and Trait Suggestive_Wife < 1` |
| at the start of the character's turn | +1 | 100% | `AgentType = diplomat and Trait Admirable_Wife > 0 and Trait WifeDiedA > 0` |

</details>

---

### Agent of Chaos

Appears on spies · **2** levels · pulls against [Foolish Conspirator](/Tarnholm/ris-wiki/wiki/traits-f#foolish-conspirator) · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Agent of Chaos** | 1 | +1 Subterfuge |
| **Master of Insurrections** | 3 | +2 Subterfuge |

<details>
<summary>What the game says at each level</summary>

**Agent of Chaos** — This spy has mastered the art of inciting revolts, knowing precisely which rumours to incite and which lies to encourage. His skills allow him to turn even the most loyal city against its masters.

**Master of Insurrections** — Having orchestrated revolts from the shadows for years, this man is the right person to destroy a city from within. Whether through manipulation of the masses or outright sabotage, his presence alone is enough to spark a revolution.


</details>

<details>
<summary>How it is gained — 1 trigger, insurrection</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| insurrection | +1 | 50% | always |

</details>

---

### Bilingual

Appears on diplomats · **3** levels.

| Level | At points | Effects |
|---|---:|---|
| **Bilingual** | 1 | +1 Negotiation, +1 Line of Sight |
| **Multilingual** | 2 | +2 Negotiation, +2 Line of Sight |
| **Translator** | 3 | +3 Negotiation, +3 Line of Sight |

<details>
<summary>What the game says at each level</summary>

**Bilingual** — This man speaks both his people's tongue, plus another foreign one which makes it useful when negotiating treaties.

**Multilingual** — This man can speak fluently in several languages, making his work in foreign cities and kingdoms much more effective.

**Translator** — This man is fluent in most major dialects throughout Europe, Africa, Asia Minor and the Middle East.


</details>

<details>
<summary>How it is gained — 3 triggers, agent created</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 30% | `AgentType = diplomat and DistanceCapital >= 80` |
| agent created | +1 | 15% | `AgentType = diplomat and DistanceCapital >= 80` |
| agent created | +1 | 5% | `AgentType = diplomat and DistanceCapital >= 80` |

</details>

---

### Bland Negotiator

Appears on diplomats · **4** levels · pulls against [Tactful](/Tarnholm/ris-wiki/wiki/traits-agents#tactful) · cannot fall back below level 5.

| Level | At points | Effects |
|---|---:|---|
| **Bland Negotiator** | 2 | -1 Negotiation |
| **Tactless Negotiator** | 6 | -2 Negotiation |
| **Discourteous** | 8 | -3 Negotiation |
| **Undiplomatic** | 12 | -4 Negotiation |

<details>
<summary>What the game says at each level</summary>

**Bland Negotiator** — This man doesn't offend anyone...and doesn't impress them either.

**Tactless Negotiator** — Lacking skill in the way he deals with most situations, this man has a talent for saying the exact wrong thing at the worst possible time.

**Discourteous** — Foreign manners and customs are not to this man's taste, and he lets foreigners know this in no uncertain terms.

**Undiplomatic** — This man has a talent for saying exactly the wrong thing when negotiating even the most delicate of treaties.


</details>

<details>
<summary>How it is gained — 4 triggers, bribery mission, diplomacy mission (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| bribery mission | +1 | 30% | `not MissionSucceeded` |
| diplomacy mission | +1 | 30% | `not MissionSucceeded and not Toggled gradual trait loss` |
| diplomacy mission | +1 | 20% | `not MissionSucceeded and Trait GoodDiplomat = 0 and Toggled gradual trait loss` |
| diplomacy mission | loses1 | 40% | `MissionSucceeded and Trait BadDiplomat > 0 and Toggled gradual trait loss` |

</details>

---

### Celtiberian Misunderstanding

Appears on diplomats · at most **1** character may hold it.

**Effects:** -1 Negotiation

> This well-meaning diplomat organized a meeting with an Iberian chief, neglecting to mention the armed Carthaginian escorts who were just a little too eager to greet their guests. He inadvertently turned a diplomatic gathering into a confusing encounter, leaving the Celtiberians both concerned and amused, and earning him a reputation for unexpected surprises.

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 15% | `TargetFactionType arevaci and FactionType carthage and not MissionSucceeded and Trait Celtiberian_Ambush < 1 and Trait DiplomatTraining < 3 and Trait Celtiberian_Challenge < 1` |

</details>

---

### Champion Diplomat

Appears on diplomats · at most **1** character may hold it.

**Effects:** +1 Negotiation

> In a bid to earn the respect of the fierce Celtiberians, this diplomat found himself thrust into a mock duel, with his sword in hand. Contrary to what was expected, he emerged victorious, to the audience’s amusement. Now, he’s a celebrated figure in Celtiberian halls, known as the “Champion".

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 15% | `TargetFactionType arevaci and MissionSucceeded and Trait Celtiberian_Challenge < 1 and Trait Celtiberian_Ambush < 1 and not CultureType celtiberian and Trait DiplomatTraining < 3` |

</details>

---

### Cultural Beliefs

Appears on diplomats · **3** levels · pulls against [Tolerant](/Tarnholm/ris-wiki/wiki/traits-agents#tolerant) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Cultural Beliefs** | 2 | -1 Negotiation |
| **Intolerant to Other Cultures** | 4 | -2 Negotiation |
| **Hates Other Cultures** | 6 | -3 Negotiation |

<details>
<summary>What the game says at each level</summary>

**Cultural Beliefs** — When one grows up being subjected to only one culture, accepting the others is always very difficult.

**Intolerant to Other Cultures** — This man is intolerant enough of other cultures to the point of constantly mocking their traditions and customs.

**Hates Other Cultures** — This man hates other cultures to the point of using their traditions and customs as derogatory terms.


</details>

<details>
<summary>How it is gained — 3 triggers, agent created, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +2 | 20% | `AgentType = diplomat and DistanceCapital >= 80` |
| agent created | +4 | 20% | `AgentType = diplomat and DistanceCapital >= 80` |
| at the end of the character's turn | +1 | 1% | `AgentType = diplomat and Trait CulturalIntolerance < 3 and Trait CulturalTolerance < 2 and Trait Ambassador < 1 and DistanceCapital < 50` |

</details>

---

### Cutthroat

Appears on assassins · **5** levels · pulls against [Inept Poisoner](/Tarnholm/ris-wiki/wiki/traits-agents#inept-poisoner) · cannot fall back below level 6.

| Level | At points | Effects |
|---|---:|---|
| **Cutthroat** | 1 | +1 Subterfuge |
| **Murderer** | 2 | +2 Subterfuge |
| **Superior Assassin** · epithet _the Killer_ | 4 | +3 Subterfuge |
| **Expert Assassin** · epithet _the Killer_ | 8 | +4 Subterfuge |
| **Master Assassin** · epithet _the Killer_ | 16 | +5 Subterfuge |

<details>
<summary>What the game says at each level</summary>

**Cutthroat** — People die. Sometimes this man just happens to be nearby when it happens.

**Murderer** — Killing has become second nature to this man. He has no qualms about removing 'targets'.

**Superior Assassin** — Is this man an assassin, or do targets conveniently die when he is near? Who can tell?

**Expert Assassin** — If you want a nice clean job, or have a particularly difficult assignment, this is your man.

**Master Assassin** — A true master brings art to his work. This man's art is sudden death, and his targets don’t even have time to realize they’ve been marked for death.


</details>

Retinue whose arrival is tied to this trait: [Famed Champion](/Tarnholm/ris-wiki/wiki/ancillaries-f#famed-champion), [Poisoner](/Tarnholm/ris-wiki/wiki/ancillaries-p#poisoner), [Sicilian Exile](/Tarnholm/ris-wiki/wiki/ancillaries-s#sicilian-exile).

<details>
<summary>How it is gained — 1 trigger, assassination mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| assassination mission | +1 | 100% | `MissionSucceeded` |

</details>

---

### Damaged Reputation

Appears on diplomats.

**Effects:** -1 Negotiation

> Some terrible rumors about this man sexual life have emerged and until now, he has been unable to completely supress them all.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 5% | `AgentType = diplomat and Trait DiplomatRumorsC < 1 and Trait Virtuous_Diplomat < 1 and Trait Unvirtuous_Diplomat > 0 and Trait DiplomatRumors < 1` |
| at the end of the character's turn | +1 | 1% | `AgentType = diplomat and Trait DiplomatRumorsC > 0` |

</details>

---

### Diplomatic Talent

Appears on diplomats · **3** levels.

| Level | At points | Effects |
|---|---:|---|
| **Diplomatic Talent** | 1 | +1 Negotiation |
| **Natural Born Diplomat** | 2 | +2 Negotiation |
| **Diplomatic Genius** | 3 | +3 Negotiation |

<details>
<summary>What the game says at each level</summary>

**Diplomatic Talent** — This man has shown a natural talent for tact and diplomacy since birth.

**Natural Born Diplomat** — This man was born with a talent for persuasion and diplomacy. He has potential.

**Diplomatic Genius** — This man is a born genius with languages, negotiation, tact and diplomacy. With experience he could become a master of his art.


</details>

<details>
<summary>How it is gained — 3 triggers, agent created</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 100% | `AgentType = diplomat` |
| agent created | +1 | 33% | `AgentType = diplomat and Trait NaturalDiplomatSkill = 1` |
| agent created | +1 | 33% | `AgentType = diplomat and Trait NaturalDiplomatSkill = 2` |

</details>

---

### Drinks wine like a Makedonian

Appears on diplomats · at most **2** characters may hold it.

**Effects:** -1 Influence

> This Greek has adopted the barbaric Makedonian custom of drinking wine unmixed with water. Proper Greeks dilute their wine with water, but he drinks it straight like some northern barbarian, sipping unmixed wine until he can barely stand.

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 20% | `TargetFactionType antigonid and CultureType Greek and Trait Drinks_Like_Macedonian_A < 1 and Trait GoodDiplomat < 3` |

</details>

---

### Father of a Girl!

Appears on diplomats.

**Effects:** -2 Movement Points

> Good News! A new baby has been born and it is a girl. For sure she will bring honour to her family!

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 60% | `AgentType = diplomat and Trait WifeGaveBirth > 0 and Trait WifeGaveBirthA < 1 and Trait WifeGaveBirthB < 1 and Trait WifeDiedA < 1 and Trait WifeDiedB < 1` |
| at the end of the character's turn | +1 | 15% | `AgentType = diplomat and Trait WifeGaveBirthB > 0` |

</details>

---

### Feared Diplomat

Appears on diplomats · at most **1** character may hold it.

**Effects:** +1 Negotiation

> Known for squeezing the lifeblood from his enemies, this man issues harsh demands that leave little room for counter-offers. After all, negotiation, in his mind, is simply another form of conquest.

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 5% | `AgentType = diplomat and Trait Bad_Tidings < 1 and Trait Unvirtuous_Diplomat > 0 and Trait GoodDiplomat > 0` |

</details>

---

### Former Soldier

Appears on diplomats.

**Effects:** +2 Personal Security

> This man has participated in many military campaigns, and has a result, he has more military training than most of his peers.

<details>
<summary>How it is gained — 1 trigger, agent created</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 10% | `AgentType = diplomat` |

</details>

---

### Fresh Diplomat

Appears on diplomats · **3** levels.

| Level | At points | Effects |
|---|---:|---|
| **Fresh Diplomat** | 1 | +4 Movement Points |
| **Experienced Diplomat** | 3 | +1 Negotiation, +6 Movement Points |
| **Elder Statesman** | 30 | -2 Movement Points, +2 Negotiation, -2 Personal Security |

<details>
<summary>What the game says at each level</summary>

**Fresh Diplomat** — Having being recently chosen by his people as their envoy, this man is full of enthusiasm and good intentions. He’s not entirely sure which fork to use at a banquet or how to spot a poisoned chalice, but by the gods, he will learn.

**Experienced Diplomat** — After surviving countless banquets and discussing numerous diplomatic deals, this man has developed the charm and posture needed for real diplomacy. His once-naive enthusiasm has been tempered by the harsh realities of negotiation.

**Elder Statesman** — This man has slowed down a bit, with advancing age and declining health. He has accrued a certain wisdom through the years, however, and his opinions are given due respect.


</details>

<details>
<summary>How it is gained — 13 triggers, agent created, at the end of the character's turn, ending a turn in a settlement, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 100% | `AgentType = diplomat` |
| at the end of the character's turn | +1 | 100% | `AgentType = diplomat and Trait DiplomatTraining < 1` |
| ending a turn in a settlement | +1 | 30% | `AgentType = diplomat and SettlementBuildingExists = academy and Trait DiplomatTraining < 2` |
| ending a turn in a settlement | +1 | 35% | `AgentType = diplomat and SettlementBuildingExists = scriptorium and Trait DiplomatTraining < 2` |
| ending a turn in a settlement | +1 | 10% | `AgentType = diplomat and SettlementBuildingExists = ludus_magnus and Trait DiplomatTraining < 3` |
| ending a turn in a settlement | +1 | 20% | `AgentType = diplomat and RemainingMPPercentage > 85 and SettlementBuildingExists = academy and Attribute Negotiation > 3 and Attribute Negotiation < 7 and Trait DiplomatTraining < 2` |
| ending a turn in a settlement | +1 | 30% | `AgentType = diplomat and RemainingMPPercentage > 85 and SettlementBuildingExists = scriptorium and Attribute Negotiation > 3 and Attribute Negotiation < 7 and Trait DiplomatTraining < 2` |
| ending a turn in a settlement | +1 | 40% | `AgentType = diplomat and RemainingMPPercentage > 85 and SettlementBuildingExists = ludus_magnus and Attribute Negotiation > 3 and Attribute Negotiation < 7 and Trait DiplomatTraining < 2` |
| ending a turn in a settlement | +1 | 30% | `AgentType = diplomat and SettlementBuildingExists = academy and Attribute Negotiation > 6 and Trait DiplomatTraining < 2` |
| ending a turn in a settlement | +1 | 10% | `AgentType = diplomat and SettlementBuildingExists = scriptorium and Attribute Negotiation > 6 and Trait DiplomatTraining < 3` |
| ending a turn in a settlement | +1 | 15% | `AgentType = diplomat and SettlementBuildingExists = ludus_magnus and Attribute Negotiation > 6 and Trait DiplomatTraining < 3` |
| diplomacy mission | +1 | 100% | `MissionSucceeded and Trait DiplomatTraining < 3 and AgentType = diplomat` |
| bribery mission | +1 | 100% | `MissionSucceeded and Trait DiplomatTraining < 3 and AgentType = diplomat` |

</details>

---

### Generous Host

Appears on diplomats · at most **1** character may hold it · never on 1 of the cultures.

**Effects:** +1 Negotiation

> Determined to demonstrate the heights of Carthaginian hospitality, this diplomat arranged an extravagant feast for a visiting Roman envoy, serving enough food and drink to satisfy a small army. It was truly a banquet fit for Melqart himself and he's now famous for his great hospitality.

<details>
<summary>Cultures that never receive it (1)</summary>

[Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 10% | `TargetFactionType romans_julii and FactionType carthage and MissionSucceeded and Trait Generous_Host < 1 and Trait Carth_Patience_Test < 1 and Trait Carth_Honey_Giver < 1 and Trait GoodDiplomat > 1` |

</details>

---

### Golden Fool

Appears on diplomats · at most **1** character may hold it · never on 1 of the cultures.

**Effects:** -1 Negotiation

> In a misguided attempt to gain favour with a fearsome Scythian warlord, this diplomat brought forth a lavish gift of gold. However, instead of admiration, the warlord tossed the gift into the nearest river, proclaiming it as useless as a broken shield. From that day forward, this man has been known as the “Golden Fool”, and his diplomatic ambitions have sunk deeper than his precious gold.

<details>
<summary>Cultures that never receive it (1)</summary>

[Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 2 triggers, bribery mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| bribery mission | +1 | 15% | `TargetFactionType royal_scythians and not MissionSucceeded and Trait Scythian_Golden_Gift < 1 and Trait DiplomatNews < 1 and Trait DiplomatTraining < 3` |
| bribery mission | +1 | 15% | `TargetFactionType scythians and not MissionSucceeded and Trait Scythian_Golden_Gift < 1 and Trait DiplomatNews < 1 and Trait DiplomatTraining < 3` |

</details>

---

### Honey-Giver

Appears on diplomats · at most **1** character may hold it.

**Effects:** -1 Negotiation

> Hoping to win over a Roman envoy, this diplomat thought it wise to reciprocate a gift of fine wine with Carthaginian honeyed dates. However, the Romans found the sweetness overwhelming and baffling, leaving him with the title “The Honey-Giver”. He learned the hard way that not all gifts are equally appreciated.

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 15% | `TargetFactionType romans_julii and FactionType carthage and not MissionSucceeded and Trait Carth_Honey_Giver < 1 and Trait Carth_Patience_Test < 1 and Trait DiplomatTraining < 3` |

</details>

---

### Inept Poisoner

Appears on assassins · **3** levels · pulls against [Cutthroat](/Tarnholm/ris-wiki/wiki/traits-agents#cutthroat) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Inept Poisoner** | 2 | -1 Subterfuge |
| **Clumsy Assassin** | 4 | -2 Subterfuge |
| **Useless Assassin** | 6 | -3 Subterfuge |

<details>
<summary>What the game says at each level</summary>

**Inept Poisoner** — This man shows little appetite for the business of assassination as his victims show little inclination to die!

**Clumsy Assassin** — This man would like to think he helps people into the afterlife. He's lying to himself.

**Useless Assassin** — A greater danger to himself than any target, this man shouldn't be allowed to play with sharp objects.


</details>

<details>
<summary>How it is gained — 1 trigger, assassination mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| assassination mission | +1 | 25% | `not MissionSucceeded` |

</details>

---

### Insistent Inviter

Appears on diplomats · at most **1** character may hold it · never on 3 of the cultures.

**Effects:** -1 Negotiation

> During treaty negotiations, this diplomat mistook a polite nod as genuine interest in Roman hospitality. Determined to impress, he repeatedly invited the Greek leader to visit Rome, each time met with increasingly awkward smiles and “no, thank yous.” Now known as the “Persistent Persuader,” he’s the talk of the Roman forum. At least his efforts earned him a warm chuckle among the senators.

<details>
<summary>Cultures that never receive it (3)</summary>

[Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic)

</details>

<details>
<summary>How it is gained — 4 triggers, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 10% | `TargetFactionType antigonid and CultureType roman and AgentType = diplomat and not MissionSucceeded and Trait Insistent_Inviter < 1 and Trait Tragedy_Misquoted < 1 and Trait DiplomatNews < 1 and Trait DiplomatTraining < …` |
| diplomacy mission | +1 | 10% | `TargetFactionType ptolemaic and CultureType roman and AgentType = diplomat and not MissionSucceeded and Trait Insistent_Inviter < 1 and Trait Tragedy_Misquoted < 1 and Trait DiplomatNews < 1 and Trait DiplomatTraining < …` |
| diplomacy mission | +1 | 10% | `TargetFactionType athens and CultureType roman and AgentType = diplomat and not MissionSucceeded and Trait Insistent_Inviter < 1 and Trait Tragedy_Misquoted < 1 and Trait DiplomatNews < 1 and Trait DiplomatTraining < 3` |
| diplomacy mission | +1 | 10% | `TargetFactionType seleucid and CultureType roman and AgentType = diplomat and not MissionSucceeded and Trait Insistent_Inviter < 1 and Trait Tragedy_Misquoted < 1 and Trait DiplomatNews < 1 and Trait DiplomatTraining < 3` |

</details>

---

### Insulted Iberian Coins

Appears on diplomats · at most **1** character may hold it.

**Effects:** -1 Negotiation

> In an unfortunate slip of the tongue, this diplomat unwittingly insulted his Iberian hosts by remarking how “primitive” their coinage appeared while talking with Carthaginian friends which was overheard by others.

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 15% | `TargetFactionType asta and FactionType carthage and not MissionSucceeded and Trait Iberian_Gold_Insult < 1 and Trait Unvirtuous_Diplomat > 0 and Trait DiplomatTraining < 3` |

</details>

---

### Latin Law Lecture

Appears on diplomats · at most **1** character may hold it · never on 3 of the cultures.

**Effects:** -1 Negotiation

> Determined to win the hearts of the tribal leaders, this diplomat tried to enlighten a tribal chief on the merits of Roman law. As he launched into a detailed lecture, he soon noticed the chief was sleeping, snoring louder than a trumpet! While his influence among the learned is undeniable, he has discovered that barbarians are not particularly impressed by lengthy lectures on the intricacies of Roman legislation.

<details>
<summary>Cultures that never receive it (3)</summary>

[Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic)

</details>

<details>
<summary>How it is gained — 2 triggers, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 10% | `TargetFactionType arverni and CultureType roman and AgentType = diplomat and not MissionSucceeded and Trait Law_Lecture < 1 and Trait Insistent_Inviter < 1 and Trait Tragedy_Misquoted < 1 and Trait DiplomatNews < 1 and T…` |
| diplomacy mission | +1 | 10% | `TargetFactionType aedui and CultureType roman and AgentType = diplomat and not MissionSucceeded and Trait Law_Lecture < 1 and Trait Insistent_Inviter < 1 and Trait Tragedy_Misquoted < 1 and Trait DiplomatNews < 1 and Tra…` |

</details>

---

### Liar

Appears on diplomats.

**Effects:** -1 Negotiation

> While negotiating a treaty, this man was discovered lying about the issue in question in order to get a more favourable agreement for him.

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 5% | `not MissionSucceeded and AgentType = diplomat and Trait DiplomatLiar < 1 and Trait Virtuous_Diplomat < 1` |

</details>

---

### Lion Diplomat

Appears on diplomats · at most **1** character may hold it.

**Effects:** +1 Negotiation · grants the epithet _the Lion_

> Hoping to impress a Libyan chieftain, this diplomat presented a live lion as a gift, thinking it would symbolize strength and respect. What he didn’t anticipate was that the lion had a mind of its own and a liking for running amok. As the magnificent beast darted through the camp, chaos erupted, and rather than respect, the chieftain's laughter rang loud and clear. Forever remembered as the “Lion Diplomat,” he gained a reputation for courage, and for bringing a bit too much excitement to the negotiations.

<details>
<summary>How it is gained — 2 triggers, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 15% | `TargetFactionType massylii and not CultureType libyan and AgentType = diplomat and not MissionSucceeded and Trait Lion_Gesture < 1 and Trait DiplomatTraining < 3` |
| diplomacy mission | +1 | 15% | `TargetFactionType masaesyli and not CultureType libyan and AgentType = diplomat and not MissionSucceeded and Trait Lion_Gesture < 1 and Trait DiplomatTraining < 3` |

</details>

---

### Local Ambassador

Appears on diplomats · pulls against [Retired Ambassador](/Tarnholm/ris-wiki/wiki/traits-agents#retired-ambassador).

**Effects:** +2 Negotiation, +2 Line of Sight, +2 Personal Security, -5 Movement Points, +10 Bribe Resistance

> This diplomat has turned this city into his residence for meetings and important discussion; this gives the inhabitants an impression of the power of their rulers, and enemies who attempt to sway them may find it more difficult. Also, his assistants and allies in town provide him with additional security and information that he would not receive if traveling.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 100% | `AgentType = diplomat and Trait Ambassador < 1 and Trait DiplomatTraining > 1 and RemainingMPPercentage > 75` |

</details>

---

### Lost baby

Appears on diplomats.

**Effects:** -2 Negotiation, -10 Movement Points, -2 Personal Security

> Sadly, a few days after giving birth to the child, the baby passed away... Many women died in pregnancy and childbirth, and infants who were born often did not survive the first few months.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 40% | `AgentType = diplomat and Trait WifeGaveBirth > 0 and Trait WifeGaveBirthA < 1 and Trait WifeGaveBirthB < 1 and Trait WifeDiedA < 1 and Trait WifeDiedB < 1` |
| at the end of the character's turn | +1 | 10% | `AgentType = diplomat and Trait WifeDiedB > 0` |

</details>

---

### Lover of Thracian Hospitality

Appears on diplomats · at most **1** character may hold it.

**Effects:** +1 Negotiation

> While negotiating with Thracian emissaries and participating in countless toasts, this man emerged from the festivities with a foggy memory and a renewed sense of camaraderie. Though he hardly remembers the night, the Thracians now consider him one of their own.

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 20% | `TargetFactionType odrysians and MissionSucceeded and Trait Thracian_Toast < 1 and Trait DiplomatDrink > 0` |

</details>

---

### Manipulative Wife

Appears on diplomats · at most **3** characters may hold it.

**Effects:** -1 Negotiation

> Truly, his wife is a beauty to behold, but must she counsel her husband on all his affairs? And what a better way to undermine the authority of a man than to ridicule him for being under a woman’s thumb? His reputation suffer as a result.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 3% | `AgentType = diplomat and Trait DiplomatWife > 0 and Trait Sickly_Wife < 1 and Trait WifeDiedA < 1 and Trait Admirable_Wife < 1 and Attribute Influence < 4 and Trait Suggestive_Wife < 1` |
| at the start of the character's turn | +1 | 100% | `AgentType = diplomat and Trait Manipulative_Wife > 0 and Trait WifeDiedA > 0` |

</details>

---

### Married

Appears on diplomats · at most **3** characters may hold it.

**Effects:** no stat effects

> No union is more profound than marriage, for it embodies the highest ideals of love, fidelity, devotion, sacrifice, and family.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 2% | `AgentType = diplomat and Trait DiplomatWife < 1 and Trait WifeDiedA < 1` |
| at the end of the character's turn | +1 | 100% | `AgentType = diplomat and Trait WifeGaveBirth > 0 and Trait WifeDiedB > 0` |

</details>

---

### Misguided Gift

Appears on diplomats · at most **1** character may hold it · never on 3 of the cultures.

**Effects:** -1 Negotiation

> What, is Rome suggesting I can’t afford silver? Hoping to impress a Macedonian noble, this envoy decided that a bronze shield would be the perfect gesture to symbolize their friendship. However, the noble's reaction suggested he had just insulted the man's entire family lineage. “Ah, a bronze shield! I see you think I’m too poor for silver!” he scoffed, leaving the diplomat embarrassed.

<details>
<summary>Cultures that never receive it (3)</summary>

[Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic)

</details>

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 10% | `TargetFactionType antigonid and CultureType roman and not MissionSucceeded and Trait Misguided_Gift < 1 and Trait Virtuous_Diplomat > 0 and Trait DiplomatTraining < 3` |

</details>

---

### Misquoted Greek Tragedy

Appears on diplomats · at most **1** character may hold it · never on 3 of the cultures.

**Effects:** -1 Negotiation

> Eager to impress the Greek dignitaries, this diplomat decided to recite a verse from Homer, hoping to charm them with his literary knowledge. However, he mistakenly mangled a famous line from Homer, transforming it into a riddle that left his audience blinking in confusion. Instead of winning hearts, he became the target of their laughter.

<details>
<summary>Cultures that never receive it (3)</summary>

[Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic)

</details>

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 10% | `TargetFactionType athens and AgentType = diplomat and not MissionSucceeded and Trait Tragedy_Misquoted < 1 and Trait DiplomatNews < 1 and Trait DiplomatTraining < 3` |

</details>

---

### Mistress

Appears on diplomats.

**Effects:** +1 Negotiation

> While on a diplomat mission, this man encountered a very attractive woman and made her his lover. The relationship is stable but the couple does not live together openly and the relationship is mostly a secret. Regardless, this man is happy and this is having a positive effect on the way he treats other people.

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 5% | `AgentType = diplomat and Trait Mistress < 1 and Trait Unvirtuous_Diplomat > 0` |

</details>

---

### Object of Rumors

Appears on diplomats · **2** levels · at most **4** characters may hold it.

| Level | At points | Effects |
|---|---:|---|
| **Object of Rumors** | 3 | -1 Negotiation |
| **Discredited Envoy** | 6 | -2 Negotiation |

<details>
<summary>What the game says at each level</summary>

**Object of Rumors** — Be it true or not, many whisper in the streets that this man has committed some terrible deeds...

**Discredited Envoy** — Multiple witnesses have claimed that this man is worse than a thief. His reputation has fallen faster than the price of olive oil during harvest season.


</details>

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 5% | `AgentType = diplomat and Trait DiplomatRumors < 2 and Trait DiplomatRumorsC < 1 and Trait DiplomatSocial < 1 and Trait Virtuous_Diplomat < 1` |
| at the end of the character's turn | +1 | 2% | `AgentType = diplomat and Trait DiplomatRumors > 0` |

</details>

---

### Outgoing

Appears on diplomats · **3** levels.

| Level | At points | Effects |
|---|---:|---|
| **Outgoing** | 3 | +1 Negotiation |
| **Gregarious Diplomat** | 6 | +2 Negotiation |
| **Manipulator of the Masses** | 10 | +3 Negotiation |

<details>
<summary>What the game says at each level</summary>

**Outgoing** — A naturally social skill, this man has a friendly personality and everywhere he goes, he makes a new friend!

**Gregarious Diplomat** — A naturally social person, this man’s ability to form alliances is as natural as breathing.

**Manipulator of the Masses** — This man is an expert in public speeches, he can make the people love or hate whomever he chooses.


</details>

<details>
<summary>How it is gained — 3 triggers, agent created, ending a turn in a settlement, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +3 | 15% | `AgentType = diplomat` |
| ending a turn in a settlement | +1 | 2% | `AgentType = diplomat and SettlementBuildingExists >= scriptorium and Trait DiplomatTraining > 1 and Trait DiplomatSocial < 3` |
| diplomacy mission | +1 | 5% | `MissionSucceeded and AgentType = diplomat and Trait DiplomatSocial < 3` |

</details>

---

### Patrician

Appears on diplomats · never on 21 of the cultures.

**Effects:** +1 Influence

> This diplomat is a member of Rome’s patrician class, the ancient and noble families who once held absolute control over the Republic. Though their political dominance has decreased over time, they continue to wield considerable influence through tradition and family prestige.

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 1 trigger, agent created</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 100% | `AgentType = diplomat and Trait Patrician_Diplomat < 1 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |

</details>

---

### Plague Survivor

Appears on diplomats · at most **4** characters may hold it.

**Effects:** +1 Influence

> By some stroke of fortune, this man survived a vicious plague that swept through the army. He now has no fear for himself, for the same man is never attacked twice, never at least fatally. And such persons not only receive the congratulations of others, but themselves also, in the elation of the moment, half entertain the vain hope that they are, for the future, safe from any disease whatsoever.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 2% | `SettlementHasPlague and Trait Plague_Survivor < 1 and IsGeneral` |

</details>

---

### Plausible

Appears on diplomats · **3** levels · pulls against [Strong Language](/Tarnholm/ris-wiki/wiki/traits-s#strong-language) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Plausible** | 2 | +10 Bribery |
| **Slick** | 4 | +20 Bribery |
| **Smooth Talker** | 6 | +30 Bribery |

<details>
<summary>What the game says at each level</summary>

**Plausible** — This man can make many outrageous proposals seem perfectly reasonable.

**Slick** — This man could talk the hind legs off a wild ass and make it believe he was the beast's best friend.

**Smooth Talker** — This man could talk the birds down from the sky and convince them they wanted to be grounded all along.


</details>

<details>
<summary>How it is gained — 4 triggers, on coming of age, bribery mission, ending a turn in a settlement, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 20% | `FatherTrait SmoothTalker >= 1` |
| bribery mission | +1 | 30% | `MissionSucceeded` |
| ending a turn in a settlement | +1 | 2% | `AgentType = diplomat and SettlementBuildingExists >= scriptorium and Trait DiplomatTraining > 1 and Trait SmoothTalker < 3` |
| at the end of the character's turn | +1 | 2% | `AgentType = diplomat and Trait DiplomatDrink < 2 and Trait SmoothTalker < 3 and Trait Unvirtuous_Diplomat > 0` |

</details>

---

### Poor Spy

Appears on spies · **3** levels · pulls against [Sneaky](/Tarnholm/ris-wiki/wiki/traits-agents#sneaky) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Poor Spy** | 2 | -1 Subterfuge, -1 Line of Sight |
| **Inferior Spy** | 4 | -2 Subterfuge, -2 Line of Sight |
| **Useless Spy** | 6 | -3 Subterfuge, -3 Line of Sight |

<details>
<summary>What the game says at each level</summary>

**Poor Spy** — It's all part of a quest for knowledge, not actual spying as such, honest!

**Inferior Spy** — The arts of spying are far from being this man's forte. He might as well carry a big sign with "I'm a Spy!" written on it.

**Useless Spy** — The attempts of this man to be a spy are pathetic, almost embarrassing, which may be the only thing that saves him from death at the hands of his 'victims'.


</details>

<details>
<summary>How it is gained — 1 trigger, spy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| spy mission | +1 | 20% | `MissionSuccessLevel = not_successful` |

</details>

---

### Pregnant Wife

Appears on diplomats · at most **2** characters may hold it.

**Effects:** +5 Bribe Resistance

> The Gods of fertility be praised! This man's wife is expecting a child!

<details>
<summary>How it is gained — 5 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 2% | `AgentType = diplomat and Trait DiplomatWife > 0 and Trait Sickly_Wife < 1 and Trait WifeGaveBirthA < 1 and Trait WifeGaveBirthB < 1 and Trait WifeDiedA < 1 and Trait WifeDiedB < 1` |
| at the end of the character's turn | +1 | 100% | `AgentType = diplomat and Trait WifeGaveBirthA > 0` |
| at the end of the character's turn | +1 | 100% | `AgentType = diplomat and Trait WifeGaveBirthB > 0` |
| at the end of the character's turn | +1 | 100% | `AgentType = diplomat and Trait WifeGaveBirth > 0 and Trait WifeDiedA > 0` |
| at the end of the character's turn | +1 | 100% | `AgentType = diplomat and Trait WifeGaveBirth > 0 and Trait WifeDiedB > 0` |

</details>

---

### Proud Father!

Appears on diplomats.

**Effects:** -2 Movement Points

> Good News! This man's wife gave birth to a healthy boy! Such a happy moment deserves to be commemorated!

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 45% | `AgentType = diplomat and Trait WifeGaveBirth > 0 and Trait WifeGaveBirthA < 1 and Trait WifeGaveBirthB < 1 and Trait WifeDiedA < 1 and Trait WifeDiedB < 1` |
| at the end of the character's turn | +1 | 15% | `AgentType = diplomat and Trait WifeGaveBirthA > 0` |

</details>

---

### Punic Language Blunder

Appears on diplomats · at most **1** character may hold it · never on 1 of the cultures.

**Effects:** -1 Negotiation

> During a tense negotiation with Carthaginians, this diplomat accidentally used the wrong word, leading to confusion and laughter in the Carthaginian side. The Carthaginians erupted in laughter, and what was meant to be a serious proposal turned into a comedy act. While he might have lost the deal, he gained a reputation as the life of the party, albeit at the expense of serious diplomacy!

<details>
<summary>Cultures that never receive it (1)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 10% | `TargetFactionType carthage and not CultureType libyan and not MissionSucceeded and Trait Carth_Language_Blunder < 1 and Trait DiplomatNews < 1 and Trait DiplomatTraining < 3` |

</details>

---

### Refuses Feasts

Appears on diplomats · at most **1** character may hold it · never on 4 of the cultures.

**Effects:** -1 Negotiation

> In a well-meaning attempt to show restraint, this diplomat politely declined a massive feast offered by a Gallic chieftain. Little did he know that in Gaul, rejecting hospitality is a major offense. Now, he finds himself in the awkward position of explaining why he insulted the Chief.

<details>
<summary>Cultures that never receive it (4)</summary>

[Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic)

</details>

<details>
<summary>How it is gained — 2 triggers, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 10% | `TargetFactionType arverni and CultureType roman and not MissionSucceeded and Trait Gallic_Feast < 1 and Trait DiplomatDrink < 1 and Trait Virtuous_Diplomat > 0 and Trait DiplomatNews < 1 and Trait DiplomatTraining < 3` |
| diplomacy mission | +1 | 10% | `TargetFactionType aedui and CultureType roman and not MissionSucceeded and Trait Gallic_Feast < 1 and Trait DiplomatDrink < 1 and Trait Virtuous_Diplomat > 0 and Trait DiplomatNews < 1 and Trait DiplomatTraining < 3` |

</details>

---

### Respected Advisor

Appears on diplomats.

**Effects:** +2 Negotiation

> Powerful people often seek out to meet with him, in order to know his interesting views of the world and ask for some trustworthy advices. Even his enemies ask for tips before they stab him in the back.

<details>
<summary>How it is gained — 3 triggers, ending a turn in a settlement, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 2% | `AgentType = diplomat and SettlementBuildingExists >= scriptorium and Trait DiplomatTraining > 1 and Trait DiplomatAdvice < 1` |
| diplomacy mission | +1 | 5% | `MissionSucceeded and AgentType = diplomat and Trait DiplomatAdvice < 1 and Trait DiplomatLiar < 1` |
| diplomacy mission | +1 | 3% | `AgentType = diplomat and Trait DiplomatAdvice < 1` |

</details>

---

### Retired Ambassador

Appears on diplomats · pulls against [Local Ambassador](/Tarnholm/ris-wiki/wiki/traits-agents#local-ambassador).

**Effects:** no stat effects

> Having packed his finest robes and last bottle of wine, this man has retired from politics.

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 100% | `AgentType = diplomat and not EndedInSettlement and Trait Ambassador > 0` |

</details>

---

### Revered Wife

Appears on diplomats · at most **5** characters may hold it.

**Effects:** +1 Negotiation

> This man's wife is adored by those who know her, she impresses every guest at your house and even the common folk speak fondly of her.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 3% | `AgentType = diplomat and Trait DiplomatWife > 0 and Trait Admirable_Wife > 0 and Trait WifeDiedA < 1 and Trait Unvirtuous_Diplomat < 1` |
| at the start of the character's turn | +1 | 100% | `AgentType = diplomat and Trait Revered_Wife > 0 and Trait WifeDiedA > 0` |

</details>

---

### Serpent Killer

Appears on diplomats · at most **1** character may hold it · never on 1 of the cultures.

**Effects:** -1 Negotiation

> In an effort to assist his Illyrian hosts, this diplomat took swift action upon finding a serpent in the royal chamber, smashing it flat with a boot as if it were a common pest. Unfortunately, the snake was the king's cherished companion, revered and adored by him. Now, he finds himself in the awkward position of apologizing profusely, while the king's courtiers whisper behind his back, dubbing him the “Serpent Killer”.

<details>
<summary>Cultures that never receive it (1)</summary>

[Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 2 triggers, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 10% | `TargetFactionType ardiaei and not CultureType thracian and not MissionSucceeded and Trait Illyrian_Serpent_Blunder < 1 and Trait DiplomatNews < 1 and Trait DiplomatTraining < 3` |
| diplomacy mission | +1 | 10% | `TargetFactionType illyrian_kingdom and not CultureType thracian and not MissionSucceeded and Trait Illyrian_Serpent_Blunder < 1 and Trait DiplomatNews < 1 and Trait DiplomatTraining < 3` |

</details>

---

### Sickly Wife

Appears on diplomats · at most **2** characters may hold it.

**Effects:** no stat effects

> This man's wife has been sick for a while and appears to have difficulty falling pregnant.

<details>
<summary>How it is gained — 3 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `AgentType = diplomat and Trait DiplomatWife > 0 and Trait WifeDiedA < 1 and Trait Sickly_Wife < 1` |
| at the end of the character's turn | +1 | 3% | `AgentType = diplomat and Trait DiplomatWife > 0 and Trait WifeDiedB > 0 and Trait Sickly_Wife < 1` |
| at the end of the character's turn | +1 | 1% | `AgentType = diplomat and Trait DiplomatWife > 0 and Trait Sickly_Wife > 0` |

</details>

---

### Smuggler Connections

Appears on assassins.

**Effects:** +1 Line of Sight

> Raised near the docks of Carthage, this man has connections to some less-than-reputable sailors. Pirates and smugglers are his allies when it comes to sneaky business at sea, and they’re always ready to raid an enemy ship or slip through a blockade unnoticed, in exchange for a cut of the loot.

<details>
<summary>How it is gained — 1 trigger, agent created</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 15% | `AgentType = assassin and SettlementName Carthage and not FactionType carthage` |

</details>

---

### Sneaky

Appears on spies · **5** levels · pulls against [Poor Spy](/Tarnholm/ris-wiki/wiki/traits-agents#poor-spy) · cannot fall back below level 6.

| Level | At points | Effects |
|---|---:|---|
| **Sneaky** | 1 | +1 Subterfuge, +1 Line of Sight |
| **Good Spy** | 2 | +2 Subterfuge, +2 Line of Sight |
| **Superior Spy** | 5 | +3 Subterfuge, +3 Line of Sight |
| **Expert Spy** | 11 | +4 Subterfuge, +4 Line of Sight |
| **Master Spy** · epithet _the Shadow_ | 20 | +5 Subterfuge, +5 Line of Sight |

<details>
<summary>What the game says at each level</summary>

**Sneaky** — It's not spying, it's a quest for knowledge! Besides, who wouldn't want to know what their enemies eat for breakfast?

**Good Spy** — This man has a taste for reading other people's correspondence, stealing their secrets, and occasionally, poorly written love letters.

**Superior Spy** — The art of espionage is no mystery to this man, and neither are the secrets of his enemies!

**Expert Spy** — This man is expert in all the skills useful to a spy, and has useful contacts in all sorts of places.

**Master Spy** — This man is a master of his trade, and would be legendary were it not for the fact he's just as good at covering his tracks.


</details>

Retinue whose arrival is tied to this trait: [Accomplice](/Tarnholm/ris-wiki/wiki/ancillaries-a#accomplice), [Clever Monkey](/Tarnholm/ris-wiki/wiki/ancillaries-c#clever-monkey), [Discreet Herbalist](/Tarnholm/ris-wiki/wiki/ancillaries-d#discreet-herbalist), [Silent Guide](/Tarnholm/ris-wiki/wiki/ancillaries-s#silent-guide).

<details>
<summary>How it is gained — 4 triggers, spy mission, insurrection</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| spy mission | +1 | 20% | `MissionSuccessLevel = slightly_successful` |
| spy mission | +1 | 80% | `MissionSuccessLevel = partly_successful` |
| spy mission | +1 | 100% | `MissionSuccessLevel = highly_successful` |
| insurrection | +1 | 25% | always |

</details>

---

### Spying Talent

Appears on spies · **3** levels.

| Level | At points | Effects |
|---|---:|---|
| **Spying Talent** | 1 | +1 Subterfuge, +2 Movement Points |
| **Natural Born Spy** | 2 | +2 Subterfuge, +4 Movement Points |
| **Natural Spying Prodigy** | 3 | +3 Subterfuge, +6 Movement Points |

<details>
<summary>What the game says at each level</summary>

**Spying Talent** — From a young age, this man had a natural gift for going unnoticed, whether sneaking out of chores or spying on rival families. Now he puts his talent to use on more important matters.

**Natural Born Spy** — Always the first to know what everyone else was up to, this man was born with a talent for getting in to places he should not be, and not getting caught. Now, with proper training, he can become a master at it.

**Natural Spying Prodigy** — A true prodigy in the art of deception, this man talent for espionage is truly great, and with experience, he could become unstoppable.


</details>

<details>
<summary>How it is gained — 3 triggers, agent created</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 100% | `AgentType = spy` |
| agent created | +1 | 33% | `AgentType = spy and Trait NaturalSpySkill = 1` |
| agent created | +1 | 20% | `AgentType = spy and Trait NaturalSpySkill = 2` |

</details>

---

### Suggestive Wife

Appears on diplomats · **3** levels · at most **5** characters may hold it.

| Level | At points | Effects |
|---|---:|---|
| **Suggestive Wife** | 1 | no stat effects |
| **Adulterous Wife** | 2 | -1 Negotiation |
| **Scandalous Wife** | 3 | -2 Negotiation |

<details>
<summary>What the game says at each level</summary>

**Suggestive Wife** — Though never caught in the act, rumours are circulating about this man's wife, particularly his wife and her supposed lovers…

**Adulterous Wife** — This man's wife engages in sexual relations with her male lover and it seems that everybody knows besides her own husband.

**Scandalous Wife** — Rumours about his adulterous wife have spread and this man is now being mocked by his political rivals for his wife seemingly huge amount of love affairs.


</details>

<details>
<summary>How it is gained — 7 triggers, at the end of the character's turn, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 3% | `AgentType = diplomat and Trait DiplomatWife > 0 and Trait Admirable_Wife < 1 and Trait WifeDiedA < 1 and Trait Revered_Wife < 1 and Trait Suggestive_Wife < 4 and Trait Manipulative_Wife < 1 and Trait Virtuous_Diplomat < …` |
| at the start of the character's turn | +1 | 100% | `AgentType = diplomat and Trait Suggestive_Wife = 1 and Trait WifeDiedA > 0` |
| at the start of the character's turn | +1 | 100% | `AgentType = diplomat and Trait Suggestive_Wife = 2 and Trait WifeDiedA > 0` |
| at the start of the character's turn | +1 | 100% | `AgentType = diplomat and Trait Suggestive_Wife = 2 and Trait WifeDiedA > 0` |
| at the start of the character's turn | +1 | 100% | `AgentType = diplomat and Trait Suggestive_Wife = 3 and Trait WifeDiedA > 0` |
| at the start of the character's turn | +1 | 100% | `AgentType = diplomat and Trait Suggestive_Wife = 3 and Trait WifeDiedA > 0` |
| at the start of the character's turn | +1 | 100% | `AgentType = diplomat and Trait Suggestive_Wife = 3 and Trait WifeDiedA > 0` |

</details>

---

### Tactful

Appears on diplomats · **5** levels · pulls against [Bland Negotiator](/Tarnholm/ris-wiki/wiki/traits-agents#bland-negotiator) · cannot fall back below level 6.

| Level | At points | Effects |
|---|---:|---|
| **Tactful** | 1 | +1 Negotiation |
| **Courteous** | 3 | +2 Negotiation |
| **Diplomatic** | 5 | +3 Negotiation |
| **Flawless Diplomatic** | 10 | +4 Negotiation |
| **Expert Diplomat** | 15 | +5 Negotiation |

<details>
<summary>What the game says at each level</summary>

**Tactful** — Diplomacy is a strength of this man's character. His ability to handle complex negotiations without starting a war is a skill that few possess.

**Courteous** — This man shows every sign of maturing into a shrewd and competent diplomatic negotiator.

**Diplomatic** — There are few diplomatic niceties that elude this man.

**Flawless Diplomatic** — This man is the consummate diplomat, urbane and assured in all circumstances.

**Expert Diplomat** — This man has mastered the art of diplomacy and tackles the most difficult negotiations with ease.


</details>

<details>
<summary>How it is gained — 6 triggers, bribery mission, diplomacy mission, ending a turn in a settlement (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| bribery mission | +1 | 100% | `MissionSucceeded` |
| diplomacy mission | +1 | 100% | `MissionSucceeded and not Toggled gradual trait loss` |
| diplomacy mission | +1 | 100% | `MissionSucceeded and Trait BadDiplomat = 0 and Toggled gradual trait loss` |
| diplomacy mission | loses1 | 15% | `not MissionSucceeded and Trait GoodDiplomat > 0 and Toggled gradual trait loss` |
| ending a turn in a settlement | +1 | 2% | `AgentType = diplomat and SettlementBuildingExists >= academy and Trait DiplomatTraining > 1 and Trait GoodDiplomat < 3` |
| ending a turn in a settlement | +1 | 2% | `AgentType = diplomat and SettlementBuildingExists >= scriptorium and Trait DiplomatTraining > 1 and Trait GoodDiplomat < 5` |

</details>

---

### Talent for Assassination

Appears on assassins · **3** levels.

| Level | At points | Effects |
|---|---:|---|
| **Talent for Assassination** | 1 | +1 Subterfuge, +2 Movement Points |
| **Natural Born Assassin** | 2 | +2 Subterfuge, +4 Movement Points |
| **Assassination Genius** | 3 | +3 Subterfuge, +6 Movement Points |

<details>
<summary>What the game says at each level</summary>

**Talent for Assassination** — This man has shown a disturbing natural talent for quietly killing and getting away with it.

**Natural Born Assassin** — This man was born with a talent for moving in and out of places without a trace, and leaving fresh corpses in his path.

**Assassination Genius** — This man is a born genius when it comes to moving unseen, getting close to people, and killing silently. With experience he could become a true killer.


</details>

<details>
<summary>How it is gained — 5 triggers, agent created</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 100% | `AgentType = assassin` |
| agent created | +1 | 33% | `AgentType = assassin and Trait NaturalAssassinSkill = 1` |
| agent created | +1 | 33% | `AgentType = assassin and Trait NaturalAssassinSkill >= 2` |
| agent created | +1 | 100% | `AgentType = assassin and SettlementBuildingExists = great_forum` |
| agent created | +2 | 100% | `AgentType = assassin and SettlementBuildingExists = curia` |

</details>

---

### Talks Over Wine

Appears on diplomats · **2** levels.

| Level | At points | Effects |
|---|---:|---|
| **Talks Over Wine** | 1 | +1 Negotiation |
| **Drunkard** | 3 | -1 Negotiation |

<details>
<summary>What the game says at each level</summary>

**Talks Over Wine** — This diplomat believes that treaties go down smoother with a fine old wine, and his negotiating skills improve after just the right amount of wine...but not too much.

**Drunkard** — This man has a fondness for strong drink, but sometimes he celebrates a deal a little too early. He sometimes appears in diplomatic meetings speaking nonsense or without being able to walk at all.


</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 5% | `AgentType = diplomat and Trait DiplomatDrink < 2 and Trait DiplomatSocial > 0 and Trait Unvirtuous_Diplomat > 0` |

</details>

---

### Tested Roman Patience

Appears on diplomats · at most **1** character may hold it · never on 1 of the cultures.

**Effects:** +1 Negotiation

> This man decided to make a Roman envoy wait a full three days before finally granting him an audience. Now known as “The Procrastinator,” he has become a figure of both awe and amusement in Carthage, with many praising his strategic delay, while the Romans shake their heads in disbelief at his approach to diplomacy.

<details>
<summary>Cultures that never receive it (1)</summary>

[Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 10% | `TargetFactionType romans_julii and FactionType carthage and MissionSucceeded and Trait Carth_Patience_Test < 1 and Trait Carth_Honey_Giver < 1 and Trait GoodDiplomat > 1 and Trait Generous_Host < 1` |

</details>

---

### Tolerant

Appears on diplomats · **3** levels · pulls against [Cultural Beliefs](/Tarnholm/ris-wiki/wiki/traits-agents#cultural-beliefs) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Tolerant** | 2 | +1 Negotiation |
| **Respects other Cultures** | 4 | +2 Negotiation |
| **Open to all Cultures** | 6 | +3 Negotiation |

<details>
<summary>What the game says at each level</summary>

**Tolerant** — Growing up in an area without a truly dominant culture has made this man sensitive to what offends followers of different cultures.

**Respects other Cultures** — He may find the basis of some cultures to be flawed, but he will not make the mistake of telling people so.

**Open to all Cultures** — This man offers total respect to the beliefs and customs of the cultures of those he encounters, even if they are totally contrary to his own.


</details>

<details>
<summary>How it is gained — 4 triggers, agent created, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +2 | 20% | `AgentType = diplomat and DistanceCapital >= 80` |
| agent created | +4 | 15% | `AgentType = diplomat and DistanceCapital >= 80` |
| at the end of the character's turn | +1 | 2% | `AgentType = diplomat and Trait CulturalTolerance < 3 and Trait Multilingual > 0 and DistanceCapital >= 50` |
| at the end of the character's turn | +1 | 1% | `AgentType = diplomat and Trait CulturalTolerance < 3 and DistanceCapital >= 100` |

</details>

---

### Uninformed Diplomat

Appears on diplomats.

**Effects:** -1 Negotiation, -3 Line of Sight

> This man seems to be always a step behind others on the most recent news.

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 3% | `not MissionSucceeded and AgentType = diplomat and Trait DiplomatUninformed < 1 and Trait DiplomatNews < 1` |

</details>

---

### Unvirtuous Emissary

Appears on diplomats.

**Effects:** +1 Negotiation

> This man seems to not have or at least show any sigh of having moral standards! While it may be something bad, it seems that he is able to get better deals when negotiating...

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 3% | `AgentType = diplomat and Trait Virtuous_Diplomat < 1 and Trait Unvirtuous_Diplomat < 1 and Trait BadDiplomat > 0` |

</details>

---

### Virtuous Emissary

Appears on diplomats.

**Effects:** +1 Negotiation

> This man lives according to very high moral standards and people can expect him to always to his best!

<details>
<summary>How it is gained — 2 triggers, agent created, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 15% | `AgentType = diplomat` |
| at the end of the character's turn | +1 | 3% | `AgentType = diplomat and Trait Virtuous_Diplomat < 1 and Trait Unvirtuous_Diplomat < 1 and Trait GoodDiplomat > 0` |

</details>

---

### Wealthy Diplomat

Appears on diplomats.

**Effects:** +1 Negotiation

> People tend to listen and to agree more with people who are generous with their coins. After all, a bribe can sometimes do what the talking cannot.

Retinue whose arrival is tied to this trait: [Translator](/Tarnholm/ris-wiki/wiki/ancillaries-t#translator).

<details>
<summary>How it is gained — 1 trigger, agent created</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 20% | `AgentType = diplomat` |

</details>

---

### Well-informed

Appears on diplomats · **2** levels.

| Level | At points | Effects |
|---|---:|---|
| **Well-informed** | 2 | +1 Negotiation, +2 Line of Sight |
| **Knows Everything** | 4 | +2 Negotiation, +4 Line of Sight |

<details>
<summary>What the game says at each level</summary>

**Well-informed** — Generally knows what's going on in the world.

**Knows Everything** — This man is known as an authority on all the major events that shape the future of the world.


</details>

Retinue whose arrival is tied to this trait: [Translator](/Tarnholm/ris-wiki/wiki/ancillaries-t#translator).

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 2% | `AgentType = diplomat and SettlementBuildingExists >= scriptorium and Trait DiplomatTraining > 1 and Trait DiplomatNews < 1` |
| diplomacy mission | +1 | 10% | `MissionSucceeded and AgentType = diplomat and Trait DiplomatNews < 1 and Trait DiplomatUninformed < 1` |

</details>

---

### Wife Died During Childbirth

Appears on diplomats.

**Effects:** -1 Negotiation, -5 Movement Points, -2 Personal Security

> The beggining of a new life and the end of another! Such a terrible fate. Many women died in pregnancy and childbirth, and infants who were born often did not survive the first few months.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 20% | `AgentType = diplomat and Trait WifeGaveBirth > 0 and Trait WifeGaveBirthA < 1 and Trait WifeGaveBirthB < 1 and Trait WifeDiedA < 1 and Trait WifeDiedB < 1` |
| at the end of the character's turn | +1 | 5% | `AgentType = diplomat and Trait WifeDiedA > 0` |

</details>

---

### Wolf Diplomat

Appears on diplomats · at most **1** character may hold it.

**Effects:** +1 Negotiation

> In a bid to earn the respect of the powerful Romans, this envoy wrapped himself in wolf skins, confusing the Romans with such an omen of victory. He's now known as the “Wolf Diplomat”, a title that makes him a popular guest with the Romans.

<details>
<summary>How it is gained — 1 trigger, diplomacy mission</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| diplomacy mission | +1 | 20% | `TargetFactionType romans_julii and CultureType celtiberian and Trait Wolf_Diplomat < 1 and Trait DiplomatTraining > 1` |

</details>

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
