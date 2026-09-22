<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: alchemist -->

# Alchemist items

A **root** class: every body holds it from the first morning.

> Fights with what it brews. Throws bombs and acid, drinks elixirs that raise a stat for a few turns, and coats blades in poison between swings.

**44 items** — [Weapons](#weapons) 3 · [Armor](#armor) 10 · [Utility](#utility) 10 · [Abilities](#abilities) 7 · [Consumables](#consumables) 14

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Apothecary's Lancet**<br>Inflicts Poison.<br>`weapon_apothecarys_lancet` | Damage 5 → 15 | Enemy · reach 1 · 5 stamina · speed 2 | `dagger` `pierce` `physical` `poison` `melee` | 0 | 80g |
| **Envenomed Kris**<br>Inflicts Bleed and Poison. Moving costs blood; standing still costs time.<br>`weapon_envenomed_kris` | Damage 13 → 23 | Enemy · reach 1 · 5 stamina · speed 2 | `dagger` `pierce` `physical` `poison` `melee` | 14 | Found |
| **Vitriol Wand**<br>Inflicts Acid.<br>`weapon_vitriol_wand` | Damage 13 → 23 | Enemy · reach 3 · 5 mana · speed 3 | `wand` `magical` `acid` `ranged` | 13 | Found |

## Armor

| Item | Stats | Traits | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | --- |
| **Choking Apron**<br>Inflicts Poison on adjacent foes.<br>`armor_choking_apron` | Defense 3 → 13<br>Movement -1<br>Resist poison 3 | — | `leather` `poison` | 10 | Found | — |
| **Everdraught Bandolier**<br>On hit taken: drink a healing potion, no turn spent.<br>`armor_everdraught_bandolier` | Defense 3 → 13<br>Movement -1 | **Survivor's Reflex** — Bloodied by a blow, you drink a healing potion at once. No turn spent. | `leather` | 11 | Found | — |
| **Ichor Coat**<br>Melee attackers are Poisoned by the blood they draw.<br>`armor_ichor_coat` | Defense 5 → 15<br>Movement -1<br>Resist poison 3 | **Spiteful Ichor** — Melee attackers are Poisoned by the blood they draw. | `leather` `poison` | 11 | Found | — |
| **Leaden Ward**<br>Drinks fire and lightning; does little against a blade.<br>`armor_leaden_ward` | Defense 2 → 12<br>Magic Defense 4 → 14<br>Movement -1<br>Resist fire 5<br>Resist lightning 5<br>Resist magical 2 | — | — | 5 | Found | — |
| **Quicksilver Mantle**<br>On elemental damage taken: become proof against that element for a turn, and strike with it.<br>`armor_quicksilver_mantle` | Defense 1 → 11<br>Movement -1 | **Adaptive** — Takes an element into itself: proof against it, and striking with it. | `cloth` | 9 | Rift only | [King Slime](Bestiary-Beast#king-slime) |
| **Rimecloth**<br>Drinks cold, and shortens the frostbitten afflictions that come with it.<br>`armor_rimecloth` | Magic Defense 3 → 13<br>Movement -1<br>Status Resist 3<br>Resist ice 6 | — | `cloth` `ice` | 3 | Found | [Slime](Bestiary-Beast#slime) |
| **Salamander Hide**<br>Drinks fire. Does nothing whatever about anything else.<br>`armor_salamander_hide` | Defense 3 → 13<br>Movement -1<br>Resist fire 6 | — | `hide` `fire` | 1 | Found | [Slime](Bestiary-Beast#slime) |
| **Stormcloth**<br>Drinks lightning. Does nothing whatever about anything else.<br>`armor_stormcloth` | Magic Defense 3 → 13<br>Movement -1<br>Resist lightning 6 | — | `cloth` `lightning` | 2 | Found | [Slime](Bestiary-Beast#slime) |
| **The Reagent Vest**<br>Increases the amount every adjacent consumable deals or heals, and gives each the poison tag.<br>`armor_reagent_vest` | Defense 2 → 12<br>Movement -1<br>Aura Amount 3 | — | `leather` `poison` | 9 | Found | — |
| **Volatile Carapace**<br>On death: deals damage in area, allies included.<br>`armor_volatile_carapace` | Defense 4 → 14<br>Movement -1<br>Resist fire 2 | **Volatile** — When it falls, it bursts. Everything nearby takes the blast. | `leather` `explosive` | 14 | Found | — |

## Utility

| Item | Stats | Use | Traits | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| **Alchemic Mastery**<br>Increases the amount every adjacent consumable deals or heals.<br>`utility_alchemic_mastery` | Aura Amount 5 → 15<br>Skill 2 | — | — | `arcane` | 6 | Found | — | — |
| **Aqua Vitae**<br>Heals three times, then grants the party a copy of your strongest.<br>`utility_aqua_vitae` | Magic Damage 2 → 12 | Yourself · 20 mana · speed 6 | — | `signature` `arcane` | 0 | Signature relic | — | bound to its bearer |
| **Everflask**<br>Adjacent consumables are not spent when used.<br>`utility_everflask` | Magic Damage 1 | — | — | `arcane` | 7 | Found | — | — |
| **Jealous Resin**<br>Blocks any attempt to steal an item from you.<br>`utility_jealous_resin` | Defense 2 | — | **Jealous Resin** — Nothing can be stolen from the bearer's grid. | `charm` `ward` | 4 | Found | — | — |
| **Long-Fuse Reagent**<br>Adjacent consumables can be thrown one tile further.<br>`utility_long_fuse_reagent` | Aura Range 1 → 2<br>Magic Damage 1 | — | — | `arcane` | 8 | Found | — | — |
| **Philosopher's Stone**<br>Summons a duplicate of an enemy that fights for you. It dies to a single hit.<br>`utility_philosophers_stone` | Magic Damage 2 | Enemy · reach 3 · 24 mana · speed 6 | — | `arcane` `illusion` | 15 | Found | — | — |
| **Reagent Harness**<br>Pays for a spell beyond your mana out of a Mana Potion instead.<br>`utility_alchemists_reservoir` | Magic Damage 1 | — | **Alchemist's Reservoir** — When a spell outruns your mana, you drink a mana draught to cast it anyway. | `satchel` `arcane` | 12 | Found | — | — |
| **Tempered Gut**<br>Immune to Poison and Acid.<br>`utility_tempered_gut` | Magic Defense 3 | — | — | `charm` | 6 | Found | — | immune to 1, 2 |
| **The Unbroken Surface**<br>Open each battle proof against blades, points and blows.<br>`utility_unbroken_surface` | — | — | — | `protective` | 2 | Rift only | [King Slime](Bestiary-Beast#king-slime) | opens the fight with a boon |
| **Wellspring Sandals**<br>Every tile you leave fills with mana: the first ally to walk through it drinks 8 back.<br>`utility_wellspring_sandals` | Movement 1 | — | — | `boots` `arcane` | 0 | Rift only | [Meandering Stag](Bestiary-Beast#meandering-stag) | — |

## Abilities

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Assayer's Eye**<br>Lays a foe's whole kit open this battle: press K over the foe to read every item it carries.<br>`ability_assayers_eye` | — | Enemy · reach 4 · 8 mana · speed 3 | `arcane` | 2 | 170g |
| **Immunity: Poison**<br>Wards yourself or an ally with Immune: Poison.<br>`ability_seal_poison` | — | Ally · reach 2 · 14 mana · speed 3 | `protective` | 4 | 255g |
| **Resistant: Poison**<br>Wards yourself or an ally with Resistant: Poison.<br>`ability_ward_poison` | — | Ally · reach 3 · 8 mana · speed 3 | `protective` | 1 | 125g |
| **Summon Golem**<br>Summons a heavy clay golem that guards whoever stands beside it. Reserves a third of your max mana.<br>`ability_summon_golem` | — | Tile · reach 2 · speed 7 | `summon` | 13 | 650g |
| **Summon Homunculus**<br>Summons a frail homunculus. One at a time; reserves a fifth of your max mana.<br>`ability_summon_homunculus` | — | Tile · reach 2 · speed 6 | `summon` `poison` | 14 | 695g |
| **The Gaff Line**<br>Hooks the target and hauls it to your side, across everything between.<br>`ability_gaff_line` | Damage 13 → 23 | Enemy · reach 5 · 9 stamina · speed 3 | `pierce` `physical` | 10 | 520g |
| **Understudy**<br>Repeats the last physical action your side took. Nothing rehearsed yet.<br>`ability_understudy` | — | Tile · reach 1 · 5 stamina · speed 4 | `physical` | 1 | 125g |

## Consumables

| Item | Stats | Use | Stack | Tags | Rank | Source |
| --- | --- | --- | :--: | --- | :--: | --- |
| **Clearwater Vial**<br>Removes every debuff from yourself.<br>`consumable_clearwater_vial` | — | Yourself · speed 2 | 9 | `potion` `restorative` | 0 | 30g |
| **Elixir of Heroism**<br>Grants Heroism.<br>`consumable_elixir_of_heroism` | — | Ally · reach 1 · speed 3 | 9 | `potion` `elixir` `restorative` | 7 | 155g |
| **Elixir of the Adept**<br>Grants Arcane Cultivation.<br>`consumable_elixir_of_the_adept` | — | Ally · reach 1 · speed 3 | 9 | `potion` `elixir` `restorative` | 5 | 120g |
| **Elixir of the Giant**<br>Grants Giant's Vigour.<br>`consumable_elixir_of_the_giant` | — | Ally · reach 1 · speed 3 | 9 | `potion` `elixir` `restorative` | 6 | 140g |
| **Fire Bomb**<br>Inflicts Burn in area.<br>`consumable_fire_bomb` | Damage 10 → 20 | Tile · reach 3 · square 1 · 4 stamina · speed 4 | 9 | `fire` | 11 | 225g |
| **Fire Stone**<br>Adjacent weapons and abilities gain fire and inflict Burn. Spent as they are used.<br>`consumable_fire_stone` | Aura Effect 4 → 14 | — | 9 | `fire` `coating` | 8 | 175g |
| **Flask of Liquid Fire**<br>Leaves Fire in area.<br>`consumable_flask_of_liquid_fire` | Damage 12 → 24 | Tile · reach 3 · square 1 · 5 stamina · speed 4 | 9 | `fire` | 12 | 245g |
| **Healing Potion**<br>Restores health.<br>`consumable_healing_potion` | Healing 30 → 60 | Ally · reach 1 · speed 2 | 9 | `potion` `restorative` | 0 | 30g |
| **Mana Potion**<br>Restores mana.<br>`consumable_mana_potion` | Restore 12 → 24 | Ally · reach 1 · speed 2 | 9 | `potion` `restorative` | 0 | 30g |
| **Oil Flask**<br>Inflicts Vulnerable: Fire in area.<br>`consumable_oil_flask` | — | Tile · reach 3 · square 1 · 5 stamina · speed 4 | 9 | `oil` | 3 | 85g |
| **Panacea**<br>Removes every debuff from an ally.<br>`consumable_panacea` | — | Ally · reach 1 · speed 3 | 9 | `potion` `restorative` | 0 | 30g |
| **Reviving Salts**<br>Revives an adjacent fallen ally at low health, while its body can still be saved.<br>`consumable_reviving_salts` | Revive 25 → 45 | Tile · reach 1 · speed 3 | 9 | `salts` `restorative` | 11 | 225g |
| **Stamina Potion**<br>Restores stamina.<br>`consumable_stamina_potion` | Restore 25 → 45 | Ally · reach 1 · speed 2 | 9 | `potion` `restorative` | 0 | 30g |
| **Witchlight Flare**<br>Throws a hard light: nothing standing in it can hide from being targeted.<br>`consumable_witchlight_flare` | — | Tile · reach 4 · square 1 · speed 2 | 3 | `light` | 0 | 30g |

