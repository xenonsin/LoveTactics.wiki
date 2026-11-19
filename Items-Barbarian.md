<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: barbarian -->

# Barbarian items

An **earned subclass**, opened by Fighter 5.

> Hits harder the worse you are hurt. Damage climbs as your own health falls, and the heaviest strikes cost health to swing.

**33 items** — [Weapons](#weapons) 5 · [Armor](#armor) 2 · [Utility](#utility) 13 · [Abilities](#abilities) 12 · [Consumables](#consumables) 1

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Traits | Statuses | Hands | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | :--: | --- | --- |
| <a name="weapon_babel_maul" id="weapon_babel_maul"></a>**Babel Maul**<br>Gain a stack of Ambition each turn. Your next hit consumes them all: increase its damage by 3 for each.<br>`weapon_babel_maul` | Damage 23 → 34 | Enemy · reach 1 · 12 stamina · speed 7 | **Ambition** — Gain a stack of Ambition at the end of each of your turns. | [Ambition](Statuses#status_ambition) | 2 | `hammer` `impact` `physical` `melee` | 14 | Rift only | [Tower-Giant](Bestiary-Construct#tower-giant) |
| <a name="weapon_labrys" id="weapon_labrys"></a>**Labrys**<br>Deals damage in area, in front of you and behind you.<br>`weapon_labrys` | Damage 9 → 19 | Tile · reach 1 · front · 12 stamina · speed 4 | — | — | — | `axe` `slash` `physical` `melee` | 8 | Rift only | [Minotaur](Bestiary-Humanoid#minotaur) |
| <a name="weapon_odachi" id="weapon_odachi"></a>**Odachi**<br>Channeled. Strikes a line of 3 tiles. A miss is rolled again once.<br>`weapon_odachi` | Damage 36 → 60 | Tile · reach 1 · line 3 · 16 stamina · speed 7 · wind-up 2 | — | — | 2 | `greatsword` `slash` `physical` `melee` | 7 | Rift only | [Oni Greatblade](Bestiary-Humanoid#oni-greatblade) |
| <a name="weapon_titans_chain" id="weapon_titans_chain"></a>**Titan's Chain**<br>Hits every foe within 2 and shoves it 1; a collision deals the hit again. Below half: +2 move, +4 damage, shoves 2.<br>`weapon_titans_chain` | Damage 9 → 19 | Tile · reach 2 · area · 14 stamina · speed 5 | **The Chains Break** — Below half health: +2 movement and +4 damage. | — | 2 | `mace` `impact` `physical` `melee` | 13 | Rift only | [Titan](Bestiary-Humanoid#titan) |
| <a name="weapon_unbroken_axe" id="weapon_unbroken_axe"></a>**Unbroken Axe**<br>Deals damage in area. Each turn in a row it lands a hit, increase damage by 2, up to 10.<br>`weapon_unbroken_axe` | Damage 10 → 22 | Tile · reach 1 · front · 10 stamina · speed 4 | **Unbroken** — Each turn in a row this axe lands a hit, increase damage by 2, up to 10. A turn without one resets it. | — | — | `axe` `slash` `physical` `melee` | 7 | Rift only | [Orc Berserker](Bestiary-Humanoid#orc-berserker) |

## Armor

| Item | Stats | Traits | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | --- |
| <a name="armor_unspent_heart" id="armor_unspent_heart"></a>**The Unspent Heart**<br>Heals its wearer hard while untouched; any wound stops it for several turns.<br>`armor_unspent_heart` | Defense 2 → 12<br>Health 10 → 30<br>Movement -2 | **Unspent Heart** — Heals while untouched. Any wound shuts it for 25 ticks. | `heavy` | 8 | Found | [Minotaur](Bestiary-Humanoid#minotaur) *(carried)* |
| <a name="armor_two_heads" id="armor_two_heads"></a>**Two Heads**<br>Each time a slash blow strikes you, your next attack strikes one more time (up to 3).<br>`armor_two_heads` | Defense 4 → 14<br>Movement -1 | **Two Heads** — Each time a slash blow strikes you, your next attack strikes one more time (up to 3). | `hide` | 15 | Rift only | — |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="utility_adrenal_surge" id="utility_adrenal_surge"></a>**Adrenaline**<br>Every blow you take pulls your next turn sooner.<br>`utility_adrenal_surge` | Speed 2 | — | **Adrenal Surge** — Taking a hit pulls your next turn sooner. The beating is the approach. | — | `belt` | 8 | Found | [Minotaur](Bestiary-Humanoid#minotaur) *(carried)* |
| <a name="utility_blood_tally" id="utility_blood_tally"></a>**Blood Tally**<br>Each Proven counts as a tenth of your health lost, for your Fury.<br>`utility_blood_tally` | — | — | **Blood Tally** — Each Proven counts as a tenth of your health lost, for your Fury. | — | `trinket` | 5 | Found | [Orc Barbarian](Adventurers#barbarian) *(carried)* |
| <a name="utility_bloodlock_bracing" id="utility_bloodlock_bracing"></a>**Bloodlock Bracing**<br>Reserves health to raise your Defense and Magic Defense.<br>`utility_bloodlock_bracing` | Defense 3 → 13<br>Magic Defense 3 → 13 | — | — | — | `charm` | 5 | Found | [Orc Berserker](Bestiary-Humanoid#orc-berserker) *(carried)* |
| <a name="utility_bottomless_gut" id="utility_bottomless_gut"></a>**Bottomless Gut**<br>A foe that dies beside you is eaten: gain a meal (+2 damage, +2 defense, -1 movement), up to 3.<br>`utility_bottomless_gut` | — | — | **Bottomless Gut** — A foe that dies beside you is eaten: gain a meal (+2 damage, +2 defense, -1 movement), up to 3. | [Full](Statuses#status_full) | `charm` | 5 | Rift only | — |
| <a name="utility_butchers_tally" id="utility_butchers_tally"></a>**Butcher's Tally**<br>Increase damage by 2 per foe you kill, up to 5 kills this battle.<br>`utility_butchers_tally` | Defense 1 | — | **Blood Fever** — Every body that hits the ground, on either side, permanently raises your Damage this battle. | — | `charm` | 5 | Found | • [Orc Barbarian](Adventurers#barbarian) *(carried)*<br>• [The Hoard-Thane](Bestiary-Humanoid#the-hoard-thane) |
| <a name="utility_oni_horn" id="utility_oni_horn"></a>**Oni Horn**<br>Below half health, or when an oni of your side falls, gain Horn Out. A critical hit taken snaps the horn.<br>`utility_oni_horn` | — | — | **The Horn** — Below half health (a Student: once wounded), or when an oni of your side falls: Horn Out. A critical hit snaps the horn. | [Bestowed](Statuses#status_bestowed)<br>[Full Horn Out](Statuses#status_full_horn_out)<br>[Horn Out](Statuses#status_horn_out)<br>[Horn Snapped](Statuses#status_horn_snapped) | `charm` | 7 | Rift only | [Oni](Bestiary-Humanoid#oni) |
| <a name="utility_keen_edge" id="utility_keen_edge"></a>**Sanguine Font**<br>Each time you lose health on your turn, your next ability deals 3 more (up to 12).<br>`utility_keen_edge` | Damage 1 | — | **Sanguine Font** — Each time you lose health on your turn, your next ability deals 3 more (up to 12). | — | `trinket` | 12 | Found | — |
| <a name="utility_scab" id="utility_scab"></a>**Scab**<br>A kill heals the health you lost this turn.<br>`utility_scab` | Defense 1 | — | **Scab** — A kill heals the health you lost this turn. | — | `trinket` | 6 | Found | — |
| <a name="utility_red_account" id="utility_red_account"></a>**The Red Account**<br>Casts Fury, and stores a blow worth one attack for every 1% of your health already spent.<br>`utility_red_account` | Defense -1<br>Damage 3 | Yourself · 8 stamina · speed 5 | — | [Empowered](Statuses#status_empowered)<br>[Fury](Statuses#status_fury) | `signature` `physical` | 5 | Signature relic | — |
| <a name="utility_red_thirst" id="utility_red_thirst"></a>**The Red Thirst**<br>Grants the bearer The Red Thirst.<br>`utility_red_thirst` | Damage 2 | Yourself · 12 stamina · speed 2 | — | [The Red Thirst](Statuses#status_red_thirst) | `dark` | 5 | Found | — |
| <a name="utility_vampiric_strike" id="utility_vampiric_strike"></a>**Vampiric Strike**<br>Adjacent weapons heal you on the damage they deal.<br>`utility_vampiric_strike` | Defense 1<br>Lifesteal 0.5 | — | — | — | `charm` | 6 | Found | — |
| <a name="utility_warpaint" id="utility_warpaint"></a>**Warpaint**<br>Each turn in a row you land a hit, increase damage by 2, up to 10. A turn without one resets it.<br>`utility_warpaint` | — | — | **Warpaint** — Each turn in a row you land a hit, increase damage by 2, up to 10. A turn without one resets it. | — | `trinket` | 7 | Rift only | [Orc Berserker](Bestiary-Humanoid#orc-berserker) |
| <a name="utility_wound_gift" id="utility_wound_gift"></a>**Wound Gift**<br>Abilities next to it are paid in health when you lack the stamina.<br>`utility_wound_gift` | Defense 1 | — | — | — | `trinket` | 5 | Found | — |

## Abilities

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_bottled_rage" id="ability_bottled_rage"></a>**Bottled Rage**<br>Consume every Bottled Rage stack: damage each adjacent foe, plus 5 per stack, and set the tiles around you alight.<br>`ability_bottled_rage` | Damage 11 → 21 | Centred on you · square 1 · 6 stamina · speed 4 | **Bottled Rage** — Each hit you take adds a stack of Bottled Rage, to 5. | [Bottled Rage](Statuses#status_bottled_rage) | `fire` `physical` | 8 | Rift only | [Goblin Brute](Bestiary-Humanoid#goblin-brute) |
| <a name="ability_desperate_strike" id="ability_desperate_strike"></a>**Desperate Strike**<br>Increase damage by 1% per 1% of missing health.<br>`ability_desperate_strike` | Damage 12 → 22 | Enemy · reach 1 · 8 stamina · speed 4 | — | — | `slash` `physical` | 9 | 475g | — |
| <a name="ability_fury" id="ability_fury"></a>**Fury**<br>Drops you to 1 health and makes you unkillable, then heals half the damage you dealt.<br>`ability_fury` | — | Yourself · 10 stamina · speed 5 | — | [Fury](Statuses#status_fury) | `physical` | 14 | 695g | — |
| <a name="ability_ghouls_bite" id="ability_ghouls_bite"></a>**Ghoul's Bite**<br>Bites an adjacent foe, Stunning it hard, and heals you for half the damage dealt.<br>`ability_ghouls_bite` | Damage 9 → 19 | Enemy · reach 1 · 10 stamina · speed 4 | — | [Stun](Statuses#status_stun) | `physical` `slash` | 5 | Rift only | [Ghoul](Bestiary-Undead#ghoul) |
| <a name="ability_jealous_roar" id="ability_jealous_roar"></a>**Jealous Roar**<br>Every foe within 2 is shoved 2 tiles away from its nearest ally.<br>`ability_jealous_roar` | — | Centred on you · diamond 2 · 10 stamina · speed 4 | — | — | `fear` | 11 | Rift only | [Green-Eyed Monster](Bestiary-Demon#green-eyed-monster) |
| <a name="ability_ogres_heave" id="ability_ogres_heave"></a>**Ogre's Heave**<br>Throw a body beside you, friend or foe, up to 4 tiles at a foe. Both take impact.<br>`ability_ogres_heave` | Damage 12 → 22 | Tile · reach 1 · 12 stamina · speed 5 | — | — | `impact` `physical` | 9 | Rift only | [Ogre](Bestiary-Beast#ogre-character_sloth_ogre) |
| <a name="ability_reckless_stance" id="ability_reckless_stance"></a>**Reckless Stance**<br>Applies Reckless.<br>`ability_reckless_stance` | — | Yourself · 4 stamina · speed 2 | — | [Reckless](Statuses#status_reckless) | `impact` | 5 | 300g | — |
| <a name="ability_red_tithe" id="ability_red_tithe"></a>**Red Tithe**<br>Pay 15% of your health. Refills your stamina.<br>`ability_red_tithe` | — | Yourself · speed 2 | — | — | `physical` | 7 | 240g | — |
| <a name="ability_spin_out" id="ability_spin_out"></a>**Spin Out**<br>Winds up for a turn, then spins 3 tiles in a line, striking every body beside the path, allies included.<br>`ability_spin_out` | Damage 10 → 24 | Tile · reach 1 · line 3 · 8 stamina · speed 4 · wind-up 5 | — | — | `impact` `physical` `melee` | 8 | Rift only | [Goblin Fanatic](Bestiary-Humanoid#goblin-fanatic) |
| <a name="ability_culling_stroke" id="ability_culling_stroke"></a>**The Culling Stroke**<br>Kills outright below a health threshold, and a kill hands the turn straight back.<br>`ability_culling_stroke` | Damage 14 → 24 | Enemy · reach 1 · 8 stamina · speed 3 | — | — | `slash` `physical` | 12 | 610g | — |
| <a name="ability_the_gullet" id="ability_the_gullet"></a>**The Gullet**<br>Swallows an adjacent non-boss foe to digest for 2 turns; while it is inside, gain +3 damage and +3 defense.<br>`ability_the_gullet` | — | Enemy · reach 1 · 10 stamina · speed 5 | **Gullet** — A blow of a quarter of its health, a stun, or its death makes it spit out what it swallowed. | [Full](Statuses#status_full)<br>[Stun](Statuses#status_stun)<br>[Swallowed](Statuses#status_swallowed) | `physical` | 5 | Rift only | [Giant Toad](Bestiary-Beast#giant-toad) |
| <a name="ability_whirlwind" id="ability_whirlwind"></a>**Whirlwind**<br>Rushes to a random tile up to four away, cutting all it passes; a body on that tile is thrown one tile.<br>`ability_whirlwind` | Damage 9 → 19 | Centred on you · area · 10 stamina · speed 5 | — | — | `wind` `slash` `physical` | 5 | Rift only | [Whirl Elemental](Bestiary-Elemental#whirl-elemental) |

## Consumables

| Item | Use | Statuses | Stack | Tags | Rank | Source | Dropped by |
| --- | --- | --- | :--: | --- | :--: | --- | --- |
| <a name="consumable_questionable_stew" id="consumable_questionable_stew"></a>**Questionable Stew**<br>An ally eats it. Half the time: heal 40% of health and Empowered. The other half: Poisoned.<br>`consumable_questionable_stew` | Ally · reach 1 · speed 2 | [Empowered](Statuses#status_empowered)<br>[Poison](Statuses#status_poison) | 9 | `food` | 7 | Rift only | [Oni Greatblade](Bestiary-Humanoid#oni-greatblade) |

