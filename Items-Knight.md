<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: knight -->

# Knight items

A **root** class: every body holds it from the first morning.

> Decides where the enemy stands. Taunts pull attacks onto you, Knockback and Halt move foes off their tiles, and a guard takes an ally's hit onto your own plate.

**68 items** — [Weapons](#weapons) 32 · [Armor](#armor) 17 · [Utility](#utility) 10 · [Abilities](#abilities) 7 · [Consumables](#consumables) 2

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Traits | Hands | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | :--: | --- | :--: | --- | --- | --- |
| **Bell-Hammer**<br>Knockback 1, and a collision hurts twice as much.<br>`weapon_bell_hammer` | Damage 13 → 23 | Enemy · reach 1 · 8 stamina · speed 4 | — | — | `mace` `impact` `physical` `melee` | 6 | Found | — | — |
| **Boar Spear**<br>Inflicts Root on the far tile.<br>`weapon_boar_spear` | Damage 16 → 26 | Tile · reach 1 · line 2 · 8 stamina · speed 3 | — | 2 | `spear` `pierce` `physical` `melee` | 14 | Found | — | — |
| **Brackish Lance**<br>Skewers a 2-tile line and leaves the far tile Wet.<br>`weapon_brackish_lance` | Damage 14 → 24 | Tile · reach 1 · line 2 · 8 stamina · speed 4 | — | 2 | `spear` `pierce` `physical` `water` `melee` | 13 | Found | [Fen Lancer](Bestiary-Humanoid#fen-lancer) *(carried)* | never in a starting kit |
| **Crescent Blade**<br>Damage ignores armor.<br>`weapon_crescent_blade` | Damage 16 → 26 | Tile · reach 1 · line 3 · 4 mana · 6 stamina · speed 4 | **Parry** — When struck by a foe your weapon can reach, spend a swing's stamina to turn the blow and cut back. | 1 | `sword` `slash` `magical` `melee` | 15 | Found | — | — |
| **Demon Bane**<br>Deals holy damage, and demons take extra.<br>`weapon_demon_bane` | Damage 10 → 20 | Enemy · reach 1 · 9 stamina · speed 3 | **Parry** — When struck by a foe your weapon can reach, spend a swing's stamina to turn the blow and cut back. | 1 | `sword` `slash` `physical` `holy` `melee` | 8 | Found | — | — |
| **Duelist's Edge**<br>Strikes an adjacent foe. On melee hit taken: inflict Duelbound on the attacker.<br>`weapon_duelists_edge` | Damage 10 → 20 | Enemy · reach 1 · 8 stamina · speed 3 | **Binding Parry** — When struck by a foe your blade can reach, spend a swing's stamina to bind them in place instead of cutting back. | 1 | `sword` `slash` `physical` `melee` | 8 | Found | — | — |
| **Exposing Pike**<br>Inflicts Vulnerable: Pierce on the far tile.<br>`weapon_exposing_pike` | Damage 16 → 26 | Tile · reach 1 · line 2 · 9 stamina · speed 3 | — | 2 | `spear` `pierce` `physical` `melee` | 14 | Found | — | — |
| **Iron Mace**<br>Knockback 2. A collision hurts everyone in it.<br>`weapon_iron_mace` | Damage 8 → 18 | Enemy · reach 1 · 8 stamina · speed 4 | — | — | `mace` `impact` `physical` `melee` | 0 | 80g | — | — |
| **Iron Spear**<br>Skewers the two tiles directly in front of you.<br>`weapon_iron_spear` | Damage 6 → 16 | Tile · reach 1 · line 2 · 8 stamina · speed 3 | — | 2 | `spear` `pierce` `physical` `melee` | 0 | 80g | — | — |
| **Iron Sword**<br>Strikes an adjacent foe, and answers an adjacent melee blow with one of its own.<br>`weapon_iron_sword` | Damage 6 → 16 | Enemy · reach 1 · 8 stamina · speed 3 | **Parry** — When struck by a foe your weapon can reach, spend a swing's stamina to turn the blow and cut back. | 1 | `sword` `slash` `physical` `melee` | 0 | 80g | — | — |
| **Knell-Point**<br>Inflicts Knell on the far tile.<br>`weapon_knell_point` | Damage 15 → 25 | Tile · reach 1 · line 2 · 10 stamina · speed 4 | — | 2 | `spear` `pierce` `physical` `melee` | 15 | Found | — | — |
| **Mailpiercer**<br>Ignores armour entirely and inflicts Halt on the far tile.<br>`weapon_mailpiercer` | Damage 16 → 26 | Tile · reach 1 · line 2 · 10 stamina · speed 4 | — | 2 | `spear` `pierce` `physical` `melee` | 15 | Found | — | — |
| **Marching Standard**<br>Skewers the two tiles ahead. While no standard of yours stands, the thrust plants one beside you.<br>`weapon_marching_standard` | Damage 16 → 26 | Tile · reach 1 · line 2 · 11 stamina · speed 4 | — | 2 | `spear` `pierce` `physical` `melee` `banner` | 15 | Found | — | — |
| **Reach of the Second Rank**<br>Skewers the two tiles ahead. Three, while an ally stands directly at your back.<br>`weapon_second_rank` | Damage 14 → 24 | Tile · reach 1 · line 2 · 9 stamina · speed 3 | — | 2 | `spear` `pierce` `physical` `melee` | 14 | Found | — | — |
| **Rimebell**<br>Knockback 2, freezing over every tile they are dragged across.<br>`weapon_rimebell` | Damage 16 → 26 | Enemy · reach 1 · 10 stamina · speed 4 | — | — | `mace` `impact` `physical` `ice` `melee` | 13 | Found | — | — |
| **Riposte Blade**<br>Turns aside an adjacent melee blow entirely, then answers it.<br>`weapon_riposte_blade` | Damage 11 → 21 | Enemy · reach 1 · 8 stamina · speed 3 | **Riposte** — Spend a swing's stamina to turn an adjacent melee attack aside entirely and run the attacker through. | 1 | `sword` `slash` `physical` `melee` | 9 | Found | — | — |
| **Shepherd's Crook**<br>Hooks a foe two tiles and advances with it.<br>`weapon_shepherds_crook` | Damage 15 → 25 | Enemy · reach 1 · 5 stamina · speed 2 | — | — | `mace` `impact` `physical` `melee` | 11 | Found | — | — |
| **Splitglass Saber**<br>Answers a melee blow by cutting back and granting you Splitglass.<br>`weapon_splitglass_saber` | Damage 12 → 22 | Enemy · reach 1 · 8 stamina · speed 3 | **Splitglass Parry** — When struck by a foe your blade can reach, spend a swing's stamina to cut back and raise Splitglass on yourself. | 1 | `sword` `slash` `physical` `melee` | 9 | Found | **[Acedia, the Unrelieved](Bestiary-Humanoid#acedia-the-unrelieved)**<br>Sloth general, #9 in the queue | — |
| **Sunderer's Answer**<br>Strikes an adjacent foe. On melee hit taken: inflict Sundered on the attacker.<br>`weapon_sunderers_answer` | Damage 12 → 22 | Enemy · reach 1 · 8 stamina · speed 3 | **Sundering Parry** — When struck by a foe your blade can reach, spend a swing's stamina to silence every trait and reflex they carry. | 1 | `sword` `slash` `physical` `melee` | 9 | Found | **[Acedia, the Unrelieved](Bestiary-Humanoid#acedia-the-unrelieved)**<br>Sloth general, #10 in the queue | — |
| **Suspension Mace**<br>Inflicts Suspended.<br>`weapon_suspension_mace` | Damage 16 → 26 | Enemy · reach 1 · 12 stamina · speed 5 | — | — | `mace` `impact` `physical` `melee` | 14 | Found | — | — |
| **The Answering Bell**<br>Knockback 2, and any melee attacker takes Knockback 2 too.<br>`weapon_answering_bell` | Damage 15 → 25 | Enemy · reach 1 · 9 stamina · speed 4 | **Shield Shove** — Melee attackers are driven two tiles back. A collision hurts them. | — | `mace` `impact` `physical` `melee` | 13 | Found | — | — |
| **The Debt-Bell**<br>Knockback 2, and deals damage in area where they land.<br>`weapon_debt_bell` | Damage 14 → 24 | Enemy · reach 1 · 10 stamina · speed 4 | — | — | `mace` `impact` `physical` `melee` | 10 | Found | — | — |
| **The Disarming Pike**<br>Inflicts Disarm on the far tile.<br>`weapon_disarming_pike` | Damage 15 → 25 | Tile · reach 1 · line 2 · 10 stamina · speed 4 | — | 2 | `spear` `pierce` `physical` `melee` | 15 | Found | — | — |
| **The Gathering Bell**<br>Hooks the target and drags them a tile toward you rather than driving them away.<br>`weapon_gathering_bell` | Damage 12 → 22 | Enemy · reach 2 · 10 stamina · speed 4 | — | — | `mace` `impact` `physical` `melee` | 7 | Found | — | — |
| **The Lending Blade**<br>Strikes an adjacent foe, stripping their guard and lending it to an ally beside you.<br>`weapon_lending_blade` | Damage 10 → 20 | Enemy · reach 1 · 8 stamina · speed 3 | **Parry** — When struck by a foe your weapon can reach, spend a swing's stamina to turn the blow and cut back. | 1 | `sword` `slash` `physical` `melee` | 8 | Found | **[Acedia, the Unrelieved](Bestiary-Humanoid#acedia-the-unrelieved)**<br>Sloth general, #8 in the queue | — |
| **The Long Fall**<br>Knockback 4. What it sells is where they land.<br>`weapon_long_fall` | Damage 2 → 12 | Enemy · reach 1 · 10 stamina · speed 4 | — | 2 | `mace` `impact` `physical` `melee` | 12 | Found | — | — |
| **The Sworn Lance**<br>Inflicts Sworn on both.<br>`weapon_sworn_lance` | Damage 14 → 24 | Tile · reach 1 · line 2 · 10 stamina · speed 4 | — | 2 | `spear` `pierce` `physical` `melee` | 13 | Found | — | — |
| **The Unclosing Edge**<br>Strikes an adjacent foe. On melee hit taken: inflict Unclosing Wound on the attacker.<br>`weapon_unclosing_edge` | Damage 12 → 22 | Enemy · reach 1 · 8 stamina · speed 3 | **Unclosing Parry** — When struck by a foe your blade can reach, spend a swing's stamina to open a wound that cannot be healed. | 1 | `sword` `slash` `physical` `melee` | 9 | Found | — | — |
| **The Warden's Tongue**<br>Strikes an adjacent foe. Every parry it throws also braces the allies beside you.<br>`weapon_wardens_tongue` | Damage 13 → 23 | Enemy · reach 1 · 8 stamina · speed 3 | **Warden's Parry** — When struck by a foe your blade can reach, spend a swing's stamina to cut back and brace every ally beside you. | 1 | `sword` `slash` `physical` `melee` | 10 | Found | **[Acedia, the Unrelieved](Bestiary-Humanoid#acedia-the-unrelieved)**<br>Sloth general, #11 in the queue | — |
| **Tidesbreak**<br>Knockback 1 and inflicts Wet on the far tile.<br>`weapon_tidesbreak` | Damage 15 → 25 | Tile · reach 1 · line 2 · 10 stamina · speed 4 | — | 2 | `spear` `pierce` `physical` `water` `melee` | 14 | Found | — | — |
| **Undertow Pike**<br>Skewers a 2-tile line and drags the far tile one step toward you.<br>`weapon_undertow_pike` | Damage 14 → 24 | Tile · reach 1 · line 2 · 11 stamina · speed 5 | — | 2 | `spear` `pierce` `physical` `water` `melee` | 13 | Found | [The Undertow](Bestiary-Humanoid#the-undertow) *(carried)* | never in a starting kit |
| **Wetstone Mace**<br>Inflicts Wet and Knockback 2.<br>`weapon_wetstone_mace` | Damage 16 → 26 | Enemy · reach 1 · 9 stamina · speed 4 | — | — | `mace` `impact` `physical` `lightning` `melee` | 10 | Found | — | — |

## Armor

| Item | Stats | Use | Traits | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| **Buckler**<br>Replaces Wait with Defend.<br>`armor_buckler` | Defense 3 → 13<br>Brace 6 → 16<br>Movement -1<br>Resist physical 1 | — | — | `shield` | 10 | Found | — | — |
| **Bulwark**<br>Replaces Wait with Defend. Melee attackers take Knockback 2.<br>`armor_bulwark_shield` | Defense 2 → 12<br>Brace 8 → 18<br>Movement -1<br>Resist impact 3<br>Resist physical 3 | — | **Shield Shove** — Melee attackers are driven two tiles back. A collision hurts them. | `shield` | 13 | Found | — | — |
| **Chainmail**<br>Medium armor. Blunts slashing and piercing blows.<br>`armor_chainmail` | Defense 2 → 12<br>Movement -1<br>Resist physical 2<br>Resist pierce 3<br>Resist slash 3 | — | — | — | 4 | Found | — | — |
| **Cuirass of the Roll**<br>Increase defense at battle start for each adjacent ally.<br>`armor_cuirass_of_the_roll` | Defense 6 → 16<br>Movement -1<br>Resist physical 2 | — | **The Muster** — Opens each battle with bonus defense for every ally already standing beside you. | `plate` | 7 | Found | — | — |
| **Oathkeeper Shield**<br>Replaces Wait with Defend, bracing every adjacent ally along with you.<br>`armor_oathkeeper_shield` | Defense 3 → 13<br>Brace 10 → 20<br>Movement -1<br>Resist impact 3<br>Resist physical 4<br>Resist pierce 3<br>Resist slash 3<br>Covers 5 | — | — | `shield` | 12 | Found | — | — |
| **Reflecting Shield**<br>Replaces Wait with Defend and gains Reflect Steel.<br>`armor_reflecting_shield` | Defense 3 → 13<br>Brace 5 → 15<br>Movement -1<br>Resist physical 1 | — | — | `shield` | 11 | Found | — | — |
| **Rimeguard**<br>Enemies standing beside its wearer are slowed to a crawl.<br>`armor_rimeguard` | Defense 3 → 13<br>Movement -2<br>Resist ice 4 | — | — | `heavy` `ice` | 7 | Found | — | — |
| **Runed Plate**<br>Heavy armor. Guards against blade and spell alike.<br>`armor_runed_plate` | Defense 6 → 16<br>Magic Defense 3 → 13<br>Movement -2<br>Resist magical 3<br>Resist physical 3 | — | — | — | 5 | Found | — | — |
| **Scale Hauberk**<br>Turns water and ice. Takes lightning badly.<br>`armor_scale_hauberk` | Defense 2<br>Movement -1<br>Resist ice 2<br>Resist lightning -4<br>Resist water 3 | — | — | `light` | 2 | Found | [Fen Lancer](Bestiary-Humanoid#fen-lancer) | never in a starting kit |
| **Shield of the Kept Wound**<br>Replaces Wait with Defend and gains Kept Wound.<br>`armor_kept_wound_shield` | Defense 3 → 13<br>Brace 5 → 15<br>Movement -1<br>Resist physical 1 | — | — | `shield` | 11 | Found | — | — |
| **Sworn Aegis**<br>Takes the first hit each turn on an adjacent ally in their place.<br>`armor_sworn_aegis` | Damage 10 → 22<br>Defense 3 → 13<br>Brace 6 → 16<br>Movement -1<br>Resist physical 1 | reach 1 · square 1 · 14 stamina · speed 5 | **Oathward** — The first hit each turn on an adjacent ally is taken by you instead. | `signature` `shield` | 0 | Signature relic | — | bound to its bearer |
| **The Aegis Unbidden**<br>Replaces Wait with Defend, warding against spells as well as steel.<br>`armor_aegis_unbidden` | Defense 3 → 13<br>Brace 5 → 15<br>Movement -1<br>Resist magical 2 | — | — | `shield` `holy` | 11 | Found | — | — |
| **The Given Guard**<br>Replaces Wait with Defend: lend your guard to every ally beside you, and go without it yourself.<br>`armor_given_guard` | Defense 4 → 14<br>Brace 6 → 16<br>Movement -1<br>Resist physical 2 | — | — | `shield` `holy` | 12 | Found | — | — |
| **The Martyr's Shield**<br>Replaces Wait with Defend, taking half of every wound your neighbours suffer.<br>`armor_martyrs_shield` | Defense 3 → 13<br>Brace 7 → 17<br>Movement -1<br>Resist physical 2 | — | — | `shield` `holy` | 12 | Found | — | — |
| **The Muster Cuirass**<br>Braces allies beside its wearer, and leaves enemies beside them open to piercing.<br>`armor_muster_cuirass` | Defense 3 → 13<br>Movement -2 | — | — | `heavy` | 6 | Found | — | — |
| **The Shared Bulwark**<br>Allies standing beside its bearer turn aside the next physical blow entirely.<br>`armor_shared_bulwark` | Defense 4 → 14<br>Brace 6 → 16<br>Movement -2 | — | — | `shield` `heavy` | 13 | Found | — | — |
| **Tower Shield**<br>Replaces Wait with Defend for a heavy brace, but inflicts Root on you until it lifts.<br>`armor_tower_shield` | Defense 4 → 14<br>Brace 11 → 21<br>Movement -1<br>Resist physical 2 | — | — | `shield` | 12 | Found | — | — |

## Utility

| Item | Stats | Use | Traits | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| **Forty-One Marks**<br>Grants bonus damage.<br>`utility_forty_one_marks` | Damage 2 → 12 | — | — | `charm` | 3 | Found | **[Acedia, the Unrelieved](Bestiary-Humanoid#acedia-the-unrelieved)**<br>Sloth general, #4 in the queue |
| **Greywatch Muster Roll**<br>Increase defense at battle start for each adjacent ally.<br>`utility_greywatch_muster_roll` | Magic Defense 2 | — | **The Muster** — Opens each battle with bonus defense for every ally already standing beside you. | `charm` | 6 | Found | — |
| **Mana Shield**<br>Wounds are paid out of mana until the pool is empty, a point for a point.<br>`utility_mana_shield` | Max Mana 6 → 18<br>Magic Defense 2 | — | — | `charm` `arcane` | 5 | Found | — |
| **Relief Horn**<br>Swap places with an adjacent ally and brace them where they land.<br>`utility_relief_horn` | Defense 2 | Ally · reach 1 · 6 stamina · speed 3 | — | `charm` | 5 | Found | — |
| **Second Wind**<br>Once per battle, survive a killing blow and rise at half health.<br>`utility_second_wind` | Defense 2<br>Luck 1 | — | **Second Wind** — Once per battle, survive a lethal blow and rise at half health. | `charm` | 0 | Found | — |
| **Shield Bash**<br>While Defending, melee attackers are Stunned. Needs a shield adjacent in the grid.<br>`utility_shield_bash` | Defense 2 | — | **Shield Bash** — While Defending, spend stamina to stun a melee attacker. Needs an adjacent shield. | `technique` | 8 | Found | — |
| **The Closed Entry**<br>Grants bonus defense.<br>`utility_closed_entry` | Defense 2 → 12 | — | — | `charm` | 2 | Found | **[Acedia, the Unrelieved](Bestiary-Humanoid#acedia-the-unrelieved)**<br>Sloth general, #3 in the queue |
| **The Names He Kept**<br>Grants bonus defense and stamina.<br>`utility_names_he_kept` | Defense 1 → 11<br>Stamina 3 → 13 | — | — | `charm` | 2 | Found | **[Acedia, the Unrelieved](Bestiary-Humanoid#acedia-the-unrelieved)**<br>Sloth general, #5 in the queue |
| **The Relief Order, Unsealed**<br>Grants bonus defense and magic defense.<br>`utility_relief_order` | Defense 2 → 12<br>Magic Defense 2 → 12 | — | — | `charm` | 3 | Found | **[Acedia, the Unrelieved](Bestiary-Humanoid#acedia-the-unrelieved)**<br>Sloth general, #6 in the queue |
| **The Struck Name**<br>Names one ally at the start of battle. Every blow on them is taken by you instead.<br>`utility_struck_name` | Defense 2 | — | **Oathward Declared** — Names one ally at the start of battle. Every blow on them is taken by you instead. | `charm` | 4 | Found | **[Acedia, the Unrelieved](Bestiary-Humanoid#acedia-the-unrelieved)**<br>Sloth general, #7 in the queue |

## Abilities

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Crack the Guard**<br>Inflicts Vulnerable: Impact.<br>`ability_crack_the_guard` | Damage 10 → 20 | Enemy · reach 1 · 10 stamina · speed 4 | `impact` `physical` `melee` | 6 | 345g |
| **Immunity: Ice**<br>Wards yourself or an ally with Immune: Ice.<br>`ability_seal_ice` | — | Ally · reach 2 · 14 mana · speed 3 | `protective` | 4 | 255g |
| **Immunity: Slash**<br>Wards yourself or an ally with Immune: Slash.<br>`ability_seal_slash` | — | Ally · reach 2 · 14 mana · speed 3 | `protective` | 4 | 255g |
| **Resistant: Ice**<br>Wards yourself or an ally with Resistant: Ice.<br>`ability_ward_ice` | — | Ally · reach 3 · 8 mana · speed 3 | `protective` | 1 | 125g |
| **Resistant: Slash**<br>Wards yourself or an ally with Resistant: Slash.<br>`ability_ward_slash` | — | Ally · reach 3 · 8 mana · speed 3 | `protective` | 1 | 125g |
| **The Backward Glance**<br>Sends one body back to the tile it stood on at the start of its last turn.<br>`ability_backward_glance` | — | Enemy · reach 6 · 12 mana · speed 3 | `arcane` | 3 | 210g |
| **The Muster Rift**<br>Sets down every living ally on open ground beside the caster.<br>`ability_muster_rift` | — | Yourself · 26 mana · speed 5 · wind-up 4 | `arcane` | 4 | 255g |

## Consumables

| Item | Stats | Use | Stack | Tags | Rank | Source | Dropped by |
| --- | --- | --- | :--: | --- | :--: | --- | --- |
| **Banneret's Steel**<br>Inspires an ally, raising their Damage and Defense.<br>`consumable_bannerets_steel` | — | Ally · reach 1 · speed 3 | 9 | `charm` | 1 | Found | **[Acedia, the Unrelieved](Bestiary-Humanoid#acedia-the-unrelieved)**<br>Sloth general, #2 in the queue |
| **Watchpost Draught**<br>Restores stamina and grants Defending.<br>`consumable_watchpost_draught` | Restore 18 → 33 | Ally · reach 1 · speed 2 | 9 | `potion` `restorative` | 1 | Found | — |

