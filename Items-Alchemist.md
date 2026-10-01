<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: alchemist -->

# Alchemist items

A **root** class: every body holds it from the first morning.

> Fights with what it brews. Throws bombs and acid, drinks elixirs that raise a stat for a few turns, and coats blades in poison between swings.

**51 items** — [Weapons](#weapons) 3 · [Armor](#armor) 10 · [Utility](#utility) 16 · [Abilities](#abilities) 7 · [Consumables](#consumables) 15

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Statuses | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| <a name="weapon_apothecarys_lancet" id="weapon_apothecarys_lancet"></a>**Apothecary's Lancet**<br>Inflicts Poison.<br>`weapon_apothecarys_lancet` | Damage 5 → 15 | Enemy · reach 1 · 5 stamina · speed 2 | [Poison](Statuses#status_poison) | `dagger` `pierce` `physical` `poison` `melee` | 0 | 80g |
| <a name="weapon_envenomed_kris" id="weapon_envenomed_kris"></a>**Envenomed Kris**<br>Inflicts Bleed and Poison. Moving costs blood; standing still costs time.<br>`weapon_envenomed_kris` | Damage 13 → 23 | Enemy · reach 1 · 5 stamina · speed 2 | [Bleed](Statuses#status_bleed)<br>[Poison](Statuses#status_poison) | `dagger` `pierce` `physical` `poison` `melee` | 14 | Found |
| <a name="weapon_vitriol_wand" id="weapon_vitriol_wand"></a>**Vitriol Wand**<br>Inflicts Acid.<br>`weapon_vitriol_wand` | Damage 13 → 23 | Enemy · reach 3 · 5 mana · speed 3 | [Acid](Statuses#status_acid) | `wand` `magical` `acid` `ranged` | 13 | Found |

## Armor

| Item | Stats | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="armor_choking_apron" id="armor_choking_apron"></a>**Choking Apron**<br>Inflicts Poison on adjacent foes.<br>`armor_choking_apron` | Defense 3 → 13<br>Movement -1<br>Resist poison 3 | — | — | `leather` `poison` | 10 | Found | — |
| <a name="armor_everdraught_bandolier" id="armor_everdraught_bandolier"></a>**Everdraught Bandolier**<br>On hit taken: drink a healing potion, no turn spent.<br>`armor_everdraught_bandolier` | Defense 3 → 13<br>Movement -1 | **Survivor's Reflex** — Bloodied by a blow, you drink a healing potion at once. No turn spent. | — | `leather` | 11 | Found | — |
| <a name="armor_ichor_coat" id="armor_ichor_coat"></a>**Ichor Coat**<br>Melee attackers are Poisoned by the blood they draw.<br>`armor_ichor_coat` | Defense 5 → 15<br>Movement -1<br>Resist poison 3 | **Spiteful Ichor** — Melee attackers are Poisoned by the blood they draw. | [Poison](Statuses#status_poison) | `leather` `poison` | 11 | Found | — |
| <a name="armor_leaden_ward" id="armor_leaden_ward"></a>**Leaden Ward**<br>Increases fire, lightning and magical resistance.<br>`armor_leaden_ward` | Defense 2 → 12<br>Magic Defense 4 → 14<br>Movement -1<br>Resist fire 5<br>Resist lightning 5<br>Resist magical 2 | — | — | — | 5 | Found | — |
| <a name="armor_quicksilver_mantle" id="armor_quicksilver_mantle"></a>**Quicksilver Mantle**<br>On elemental damage taken: become proof against that element for a turn, and strike with it.<br>`armor_quicksilver_mantle` | Defense 1 → 11<br>Movement -1 | **Adaptive** — Takes an element into itself: proof against it, and striking with it. | — | `cloth` | 9 | Rift only | [King Slime](Bestiary-Beast#king-slime) |
| <a name="armor_rimecloth" id="armor_rimecloth"></a>**Rimecloth**<br>Increases ice and status resistance.<br>`armor_rimecloth` | Magic Defense 3 → 13<br>Movement -1<br>Status Resist 3<br>Resist ice 6 | — | — | `cloth` `ice` | 3 | Found | [Slime](Bestiary-Beast#slime) |
| <a name="armor_salamander_hide" id="armor_salamander_hide"></a>**Salamander Hide**<br>Increases fire resistance.<br>`armor_salamander_hide` | Defense 3 → 13<br>Movement -1<br>Resist fire 6 | — | — | `hide` `fire` | 1 | Found | [Slime](Bestiary-Beast#slime) |
| <a name="armor_stormcloth" id="armor_stormcloth"></a>**Stormcloth**<br>Increases lightning resistance.<br>`armor_stormcloth` | Magic Defense 3 → 13<br>Movement -1<br>Resist lightning 6 | — | — | `cloth` `lightning` | 2 | Found | [Slime](Bestiary-Beast#slime) |
| <a name="armor_reagent_vest" id="armor_reagent_vest"></a>**The Reagent Vest**<br>Increases the amount every adjacent consumable deals or heals, and gives each the poison tag.<br>`armor_reagent_vest` | Defense 2 → 12<br>Movement -1<br>Aura Amount 3 | — | — | `leather` `poison` | 9 | Found | — |
| <a name="armor_volatile_carapace" id="armor_volatile_carapace"></a>**Volatile Carapace**<br>On death: deals damage in area, allies included.<br>`armor_volatile_carapace` | Defense 4 → 14<br>Movement -1<br>Resist fire 2 | **Volatile** — When it falls, it bursts. Everything nearby takes the blast. | — | `leather` `explosive` | 14 | Found | — |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_alchemic_mastery" id="utility_alchemic_mastery"></a>**Alchemic Mastery**<br>Increases the amount every adjacent consumable deals or heals.<br>`utility_alchemic_mastery` | Aura Amount 5 → 15<br>Skill 2 | — | — | — | `arcane` | 6 | Found | — | — |
| <a name="utility_aqua_vitae" id="utility_aqua_vitae"></a>**Aqua Vitae**<br>Heals three times, then grants the party a copy of your strongest.<br>`utility_aqua_vitae` | Magic Damage 2 → 12 | Yourself · 20 mana · speed 6 | — | — | `signature` `arcane` | 0 | Signature relic | — | bound to its bearer |
| <a name="utility_copycat" id="utility_copycat"></a>**Copycat**<br>When a foe's weapon hits you, you get a copy of it until you use it.<br>`utility_copycat` | — | — | **Copycat** — When a foe's weapon hits you, you get a copy of it until you use it. | — | `offensive` | 11 | Rift only | [Mimic Slime](Bestiary-Beast#mimic-slime) | — |
| <a name="utility_everflask" id="utility_everflask"></a>**Everflask**<br>Adjacent consumables are not spent when used.<br>`utility_everflask` | Magic Damage 1 | — | — | — | `arcane` | 7 | Found | — | — |
| <a name="utility_jealous_resin" id="utility_jealous_resin"></a>**Jealous Resin**<br>Blocks any attempt to steal an item from you.<br>`utility_jealous_resin` | Defense 2 | — | **Jealous Resin** — Nothing can be stolen from the bearer's grid. | — | `charm` `ward` | 4 | Found | — | — |
| <a name="utility_long_fuse_reagent" id="utility_long_fuse_reagent"></a>**Long-Fuse Reagent**<br>Adjacent consumables can be thrown one tile further.<br>`utility_long_fuse_reagent` | Aura Range 1 → 2<br>Magic Damage 1 | — | — | — | `arcane` | 8 | Found | — | — |
| <a name="utility_mirror_mask" id="utility_mirror_mask"></a>**Mirror Mask**<br>Each battle opens with a fragile copy of you beside you; the first blow meant for you hits it instead.<br>`utility_mirror_mask` | — | — | **Mirror Mask** — Each battle opens with a fragile copy of you beside you; the first blow meant for you hits it instead. | — | `protective` | 12 | Rift only | [Many-Faced King](Bestiary-Beast#many-faced-king) | — |
| <a name="utility_philosophers_stone" id="utility_philosophers_stone"></a>**Philosopher's Stone**<br>Summons a duplicate of an enemy that fights for you. It dies to a single hit.<br>`utility_philosophers_stone` | Magic Damage 2 | Enemy · reach 3 · 24 mana · speed 6 | — | — | `arcane` `illusion` | 15 | Found | — | — |
| <a name="utility_alchemists_reservoir" id="utility_alchemists_reservoir"></a>**Reagent Harness**<br>Pays for a spell beyond your mana out of a Mana Potion instead.<br>`utility_alchemists_reservoir` | Magic Damage 1 | — | **Alchemist's Reservoir** — When a spell outruns your mana, you drink a mana draught to cast it anyway. | — | `satchel` `arcane` | 12 | Found | — | — |
| <a name="utility_second_self" id="utility_second_self"></a>**Second Self**<br>When you fall, a copy of you with half your health fights on for two turns.<br>`utility_second_self` | — | — | **Second Self** — When you fall, a copy of you with half your health fights on for two turns. | — | `protective` | 12 | Rift only | [Many-Faced King](Bestiary-Beast#many-faced-king) | — |
| <a name="utility_smelling_salts" id="utility_smelling_salts"></a>**Smelling Salts**<br>The first time each fight you are Charmed, you come to your senses at once.<br>`utility_smelling_salts` | — | — | **Smelling Salts** — The first time each fight you are Charmed, you come to your senses at once. | [Charm](Statuses#status_charm) | `defensive` | 13 | Rift only | **[Luxuria, Queen of the Succubi](Bestiary-Demon#luxuria-queen-of-the-succubi)**<br>Lust general, #3 in the queue | — |
| <a name="utility_tempered_gut" id="utility_tempered_gut"></a>**Tempered Gut**<br>Immune to Poison and Acid.<br>`utility_tempered_gut` | Magic Defense 3 | — | — | [Acid](Statuses#status_acid)<br>[Poison](Statuses#status_poison) | `charm` | 6 | Found | — | immune to [Acid](Statuses#status_acid), [Poison](Statuses#status_poison) |
| <a name="utility_envious_glass" id="utility_envious_glass"></a>**The Envious Glass**<br>At the opening bell, a copy of your strongest foe stands and fights at your side.<br>`utility_envious_glass` | Magic Defense 2 → 12 | — | **Covetous Reflection** — At the opening bell she takes the shape of the strongest foe on the field, and it fights for her. | — | `relic` | 8 | Rift only | **[Livia, the Unborn](Bestiary-Humanoid#livia-the-unborn)**<br>Envy general, #1 in the queue | cannot be stolen |
| <a name="utility_second_vessel" id="utility_second_vessel"></a>**The Second Vessel**<br>Increase damage by 5 against a foe with more health than you, or against any foe while your copy stands.<br>`utility_second_vessel` | Magic Defense 1 → 11 | — | **Covetous Eye** — Increase damage by 5 against a foe with more health than you, or against any foe while your copy stands. | — | `relic` | 7 | Rift only | **[Glass-Eater](Bestiary-Construct#glass-eater)**<br>Envy lieutenant, #1 in the queue | cannot be stolen |
| <a name="utility_unbroken_surface" id="utility_unbroken_surface"></a>**The Unbroken Surface**<br>Open each battle proof against blades, points and blows.<br>`utility_unbroken_surface` | — | — | — | [Immune: Impact](Statuses#status_immune_impact)<br>[Immune: Pierce](Statuses#status_immune_pierce)<br>[Immune: Slash](Statuses#status_immune_slash) | `protective` | 2 | Rift only | [King Slime](Bestiary-Beast#king-slime) | opens the fight with a boon |
| <a name="utility_wellspring_sandals" id="utility_wellspring_sandals"></a>**Wellspring Sandals**<br>Every tile you leave fills with mana: the first ally to walk through it drinks 8 back.<br>`utility_wellspring_sandals` | Movement 1 | — | — | — | `boots` `arcane` | 0 | Rift only | [Meandering Stag](Bestiary-Beast#meandering-stag) | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| <a name="ability_assayers_eye" id="ability_assayers_eye"></a>**Assayer's Eye**<br>Lays a foe's whole kit open this battle: press K over the foe to read every item it carries.<br>`ability_assayers_eye` | — | Enemy · reach 4 · 8 mana · speed 3 | — | `arcane` | 2 | 170g |
| <a name="ability_seal_poison" id="ability_seal_poison"></a>**Immunity: Poison**<br>Wards yourself or an ally with Immune: Poison.<br>`ability_seal_poison` | — | Ally · reach 2 · 14 mana · speed 3 | [Immune: Poison](Statuses#status_immune_poison) | `protective` | 4 | 255g |
| <a name="ability_ward_poison" id="ability_ward_poison"></a>**Resistant: Poison**<br>Wards yourself or an ally with Resistant: Poison.<br>`ability_ward_poison` | — | Ally · reach 3 · 8 mana · speed 3 | [Resistant: Poison](Statuses#status_resistant_poison) | `protective` | 1 | 125g |
| <a name="ability_summon_golem" id="ability_summon_golem"></a>**Summon Golem**<br>Summons a heavy clay golem that guards whoever stands beside it. Reserves a third of your max mana.<br>`ability_summon_golem` | — | Tile · reach 2 · speed 7 | — | `summon` | 13 | 650g |
| <a name="ability_summon_homunculus" id="ability_summon_homunculus"></a>**Summon Homunculus**<br>Summons a frail homunculus. One at a time; reserves a fifth of your max mana.<br>`ability_summon_homunculus` | — | Tile · reach 2 · speed 6 | — | `summon` `poison` | 14 | 695g |
| <a name="ability_gaff_line" id="ability_gaff_line"></a>**The Gaff Line**<br>Hooks the target and hauls it to your side, across everything between.<br>`ability_gaff_line` | Damage 13 → 23 | Enemy · reach 5 · 9 stamina · speed 3 | — | `pierce` `physical` | 10 | 520g |
| <a name="ability_understudy" id="ability_understudy"></a>**Understudy**<br>Repeats the last physical action your side took. Nothing rehearsed yet.<br>`ability_understudy` | — | Tile · reach 1 · 5 stamina · speed 4 | — | `physical` | 1 | 125g |

## Consumables

| Item | Stats | Use | Statuses | Stack | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | :--: | --- | --- |
| <a name="consumable_clearwater_vial" id="consumable_clearwater_vial"></a>**Clearwater Vial**<br>Removes every debuff from yourself.<br>`consumable_clearwater_vial` | — | Yourself · speed 2 | — | 9 | `potion` `restorative` | 0 | 30g | — |
| <a name="consumable_elixir_of_heroism" id="consumable_elixir_of_heroism"></a>**Elixir of Heroism**<br>Grants Heroism.<br>`consumable_elixir_of_heroism` | — | Ally · reach 1 · speed 3 | [Heroism](Statuses#status_heroism) | 9 | `potion` `elixir` `restorative` | 7 | 155g | — |
| <a name="consumable_elixir_of_the_adept" id="consumable_elixir_of_the_adept"></a>**Elixir of the Adept**<br>Grants Arcane Cultivation.<br>`consumable_elixir_of_the_adept` | — | Ally · reach 1 · speed 3 | [Arcane Cultivation](Statuses#status_arcane_cultivation) | 9 | `potion` `elixir` `restorative` | 5 | 120g | — |
| <a name="consumable_elixir_of_the_giant" id="consumable_elixir_of_the_giant"></a>**Elixir of the Giant**<br>Grants Giant's Vigour.<br>`consumable_elixir_of_the_giant` | — | Ally · reach 1 · speed 3 | [Giant's Vigour](Statuses#status_giants_vigour) | 9 | `potion` `elixir` `restorative` | 6 | 140g | — |
| <a name="consumable_fire_bomb" id="consumable_fire_bomb"></a>**Fire Bomb**<br>Inflicts Burn in area.<br>`consumable_fire_bomb` | Damage 10 → 20 | Tile · reach 3 · square 1 · 4 stamina · speed 4 | [Burn](Statuses#status_burn) | 9 | `fire` | 11 | 225g | — |
| <a name="consumable_fire_stone" id="consumable_fire_stone"></a>**Fire Stone**<br>Adjacent weapons and abilities gain fire and inflict Burn. Spent as they are used.<br>`consumable_fire_stone` | Aura Effect 4 → 14 | — | [Burn](Statuses#status_burn) | 9 | `fire` `coating` | 8 | 175g | — |
| <a name="consumable_flask_of_liquid_fire" id="consumable_flask_of_liquid_fire"></a>**Flask of Liquid Fire**<br>Leaves Fire in area.<br>`consumable_flask_of_liquid_fire` | Damage 12 → 24 | Tile · reach 3 · square 1 · 5 stamina · speed 4 | — | 9 | `fire` | 12 | 245g | — |
| <a name="consumable_healing_potion" id="consumable_healing_potion"></a>**Healing Potion**<br>Restores health.<br>`consumable_healing_potion` | Healing 30 → 60 | Ally · reach 1 · speed 2 | — | 9 | `potion` `restorative` | 0 | 30g | — |
| <a name="consumable_mana_potion" id="consumable_mana_potion"></a>**Mana Potion**<br>Restores mana.<br>`consumable_mana_potion` | Restore 12 → 24 | Ally · reach 1 · speed 2 | — | 9 | `potion` `restorative` | 0 | 30g | — |
| <a name="consumable_oil_flask" id="consumable_oil_flask"></a>**Oil Flask**<br>Inflicts Vulnerable: Fire in area.<br>`consumable_oil_flask` | — | Tile · reach 3 · square 1 · 5 stamina · speed 4 | [Vulnerable: Fire](Statuses#status_vulnerable_fire) | 9 | `oil` | 3 | 85g | — |
| <a name="consumable_panacea" id="consumable_panacea"></a>**Panacea**<br>Removes every debuff from an ally.<br>`consumable_panacea` | — | Ally · reach 1 · speed 3 | — | 9 | `potion` `restorative` | 0 | 30g | — |
| <a name="consumable_reviving_salts" id="consumable_reviving_salts"></a>**Reviving Salts**<br>Revives an adjacent fallen ally at low health, while its body can still be saved.<br>`consumable_reviving_salts` | Revive 25 → 45 | Tile · reach 1 · speed 3 | — | 9 | `salts` `restorative` | 11 | 225g | — |
| <a name="consumable_stamina_potion" id="consumable_stamina_potion"></a>**Stamina Potion**<br>Restores stamina.<br>`consumable_stamina_potion` | Restore 25 → 45 | Ally · reach 1 · speed 2 | — | 9 | `potion` `restorative` | 0 | 30g | — |
| <a name="consumable_vitae" id="consumable_vitae"></a>**Vitae**<br>Heal 60% of your max health and increase damage by 3 for 3 turns. Then you carry the Thirst for 3 turns.<br>`consumable_vitae` | — | Yourself · speed 3 | [Vitae](Statuses#status_vitae) | 3 | `restorative` `blood` | 7 | Rift only | [Blood-Ghoul](Bestiary-Humanoid#blood-ghoul) |
| <a name="consumable_witchlight_flare" id="consumable_witchlight_flare"></a>**Witchlight Flare**<br>Throws a hard light: nothing standing in it can hide from being targeted.<br>`consumable_witchlight_flare` | — | Tile · reach 4 · square 1 · speed 2 | — | 3 | `light` | 0 | 30g | — |

