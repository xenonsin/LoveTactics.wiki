<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: alchemist -->

# Alchemist items

A **root** class: every body holds it from the first morning.

> Fights with what it brews. Throws bombs and acid, drinks elixirs that raise a stat for a few turns, and coats blades in poison between swings.

**44 items** — [Weapons](#weapons) 3 · [Armor](#armor) 10 · [Utility](#utility) 10 · [Abilities](#abilities) 7 · [Consumables](#consumables) 14

Rank is the 1–9 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. See [Items](Items) for the whole catalogue.

## Weapons

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Apothecary's Lancet**<br>Inflicts Poison.<br>*The Alchemist calls it a delivery mechanism. It is, in fairness, a very small knife.*<br>`weapon_apothecarys_lancet` | Damage 5 → 15 | Enemy · reach 1 · 5 stamina · speed 2 | `dagger` `pierce` `physical` `poison` `melee` | 1 | 80g |
| **Envenomed Kris**<br>Inflicts Bleed and Poison. Moving costs blood; standing still costs time.<br>*The Alchemist sells the blade at cost. The refills are where the money is.*<br>`weapon_envenomed_kris` | Damage 13 → 23 | Enemy · reach 1 · 5 stamina · speed 2 | `dagger` `pierce` `physical` `poison` `melee` | 7 | Found |
| **Vitriol Wand**<br>Inflicts Acid.<br>*It barely stings. That is not what it is for.*<br>`weapon_vitriol_wand` | Damage 13 → 23 | Enemy · reach 3 · 5 mana · speed 3 | `wand` `magical` `acid` `ranged` | 7 | Found |

## Armor

| Item | Stats | Traits | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Choking Apron**<br>Inflicts Poison on adjacent foes.<br>*The Crucible's benches are ventilated. The aprons were the cheaper half of the solution.*<br>`armor_choking_apron` | Defense 3 → 13<br>Movement -1<br>Resist poison 3 | — | `leather` `poison` | 5 | Found |
| **Everdraught Bandolier**<br>On hit taken: drink a healing potion, no turn spent.<br>*The Crucible fits it free to anyone who buys the potions to fill it, which is the entire idea.*<br>`armor_everdraught_bandolier` | Defense 3 → 13<br>Movement -1 | **Survivor's Reflex** — Bloodied by a blow, you drink a healing potion at once. No turn spent. | `leather` | 5 | Found |
| **Ichor Coat**<br>Melee attackers are Poisoned by the blood they draw.<br>*The Crucible's alchemists are asked, at intake, whether they consent to what is already in them.*<br>`armor_ichor_coat` | Defense 5 → 15<br>Movement -1<br>Resist poison 3 | **Spiteful Ichor** — Melee attackers are Poisoned by the blood they draw. | `leather` `poison` | 6 | Found |
| **Leaden Ward**<br>Drinks fire and lightning; does little against a blade.<br>*The alchemists wear it over everything else. What they work with does not care how brave you are.*<br>`armor_leaden_ward` | Defense 2 → 12<br>Magic Defense 4 → 14<br>Movement -1<br>Resist fire 5<br>Resist lightning 5<br>Resist magical 2 | — | — | 5 | Found |
| **Quicksilver Mantle**<br>On elemental damage taken: become proof against that element for a turn, and strike with it.<br>*Whatever you show it, it has already started becoming.*<br>`armor_quicksilver_mantle` | Defense 1 → 11<br>Movement -1 | **Adaptive** — Takes an element into itself: proof against it, and striking with it. | `cloth` | 6 | Rift only |
| **Rimecloth**<br>Drinks cold, and shortens the frostbitten afflictions that come with it.<br>*The Crucible keeps a bolt of it in every ice-house and replaces it on a schedule nobody argues with.*<br>`armor_rimecloth` | Magic Defense 3 → 13<br>Movement -1<br>Status Resist 3<br>Resist ice 6 | — | `cloth` `ice` | 2 | Found |
| **Salamander Hide**<br>Drinks fire. Does nothing whatever about anything else.<br>*The Crucible sells the bombs on the next shelf along and has never seen the arrangement as a problem.*<br>`armor_salamander_hide` | Defense 3 → 13<br>Movement -1<br>Resist fire 6 | — | `hide` `fire` | 2 | Found |
| **Stormcloth**<br>Drinks lightning. Does nothing whatever about anything else.<br>*The Crucible weaves the earthing wire in and bills for it separately, as a courtesy.*<br>`armor_stormcloth` | Magic Defense 3 → 13<br>Movement -1<br>Resist lightning 6 | — | `cloth` `lightning` | 2 | Found |
| **The Reagent Vest**<br>Increases the amount every adjacent consumable deals or heals, and gives each the poison tag.<br>*The Crucible issues it to the ones who stopped asking what a thing does and started asking what it does next.*<br>`armor_reagent_vest` | Defense 2 → 12<br>Movement -1<br>Aura Amount 3 | — | `leather` `poison` | 4 | Found |
| **Volatile Carapace**<br>On death: deals damage in area, allies included.<br>*The Crucible logs it as a containment vessel. The containment is understood to be temporary.*<br>`armor_volatile_carapace` | Defense 4 → 14<br>Movement -1<br>Resist fire 2 | **Volatile** — When it falls, it bursts. Everything nearby takes the blast. | `leather` `explosive` | 6 | Found |

## Utility

| Item | Stats | Use | Traits | Tags | Rank | Source | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| **Alchemic Mastery**<br>Increases the amount every adjacent consumable deals or heals.<br>*Dead weight on its own. Every bomb in the satchel would like to sit beside it.*<br>`utility_alchemic_mastery` | Aura Amount 5 → 15<br>Skill 2 | — | — | `arcane` | 3 | Found | — |
| **Aqua Vitae**<br>Heals three times, then grants the party a copy of your strongest.<br>*The water of life. She has poured out a great deal of it, and asked for none back.*<br>`utility_aqua_vitae` | Magic Damage 2 → 12 | Yourself · 20 mana · speed 6 | — | `signature` `arcane` | 1 | Signature relic | bound to its bearer |
| **Everflask**<br>Adjacent consumables are not spent when used.<br>*The Crucible's most coveted charm. A bomb that never runs out is the whole trade's dream.*<br>`utility_everflask` | Magic Damage 1 | — | — | `arcane` | 3 | Found | — |
| **Jealous Resin**<br>Blocks any attempt to steal an item from you.<br>*Envy taught the Crucible what a thing is worth to the man who does not have it. The pot is what they did with the lesson.*<br>`utility_jealous_resin` | Defense 2 | — | **Jealous Resin** — Nothing can be stolen from the bearer's grid. | `charm` `ward` | 2 | Found | — |
| **Long-Fuse Reagent**<br>Adjacent consumables can be thrown one tile further.<br>*Dead weight on its own. Slot it beside the thing you would rather keep at arm's length.*<br>`utility_long_fuse_reagent` | Aura Range 1 → 2<br>Magic Damage 1 | — | — | `arcane` | 3 | Found | — |
| **Philosopher's Stone**<br>Summons a duplicate of an enemy that fights for you. It dies to a single hit.<br>*A mage copies itself, which is Pride. An alchemist copies someone else, which is Envy. The general has no shape until it has seen yours.*<br>`utility_philosophers_stone` | Magic Damage 2 | Enemy · reach 3 · 24 mana · speed 6 | — | `arcane` `illusion` | 8 | Found | — |
| **Reagent Harness**<br>Pays for a spell beyond your mana out of a Mana Potion instead.<br>*Not a way of having more magic. A way of having more supplies.*<br>`utility_alchemists_reservoir` | Magic Damage 1 | — | **Alchemist's Reservoir** — When a spell outruns your mana, you drink a mana draught to cast it anyway. | `satchel` `arcane` | 5 | Found | — |
| **Tempered Gut**<br>Immune to Poison and Acid.<br>*Taken in doses too small to kill. The Crucible is very precise about how small.*<br>`utility_tempered_gut` | Magic Defense 3 | — | — | `charm` | 4 | Found | immune to 1, 2 |
| **The Unbroken Surface**<br>Open each battle proof against blades, points and blows.<br>*The Crucible has a standing offer for a whole one. Nobody has ever brought a whole one.*<br>`utility_unbroken_surface` | — | — | — | `protective` | 4 | Rift only | opens the fight with a boon |
| **Wellspring Sandals**<br>Every tile you leave fills with mana: the first ally to walk through it drinks 8 back.<br>*Somebody walked a very long way in these, and did not arrive anywhere in particular.*<br>`utility_wellspring_sandals` | Movement 1 | — | — | `boots` `arcane` | 3 | Rift only | — |

## Abilities

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Assayer's Eye**<br>Lays a foe's whole kit open this battle: press K over the foe to read every item it carries.<br>*An assay tells you what a thing is truly made of. Envy asks the same of a man's pockets.*<br>`ability_assayers_eye` | — | Enemy · reach 4 · 8 mana · speed 3 | `arcane` | 1 | 80g |
| **Immunity: Poison**<br>Wards yourself or an ally with Immune: Poison.<br>*The venom looks for a vein and finds a theorem.*<br>`ability_seal_poison` | — | Ally · reach 2 · 14 mana · speed 3 | `protective` | 5 | 410g |
| **Resistant: Poison**<br>Wards yourself or an ally with Resistant: Poison.<br>*The rot is patient. The bench that brewed it is more so.*<br>`ability_ward_poison` | — | Ally · reach 3 · 8 mana · speed 3 | `protective` | 2 | 165g |
| **Summon Golem**<br>Summons a heavy clay golem that guards whoever stands beside it. Reserves a third of your max mana.<br>*The Crucible will not make you braver. It will sell you something that already is.*<br>`ability_summon_golem` | — | Tile · reach 2 · speed 7 | `summon` | 8 | 660g |
| **Summon Homunculus**<br>Summons a frail homunculus. One at a time; reserves a fifth of your max mana.<br>*Cheap, expendable, and rotting the entire time. The Crucible built it that way deliberately.*<br>`ability_summon_homunculus` | — | Tile · reach 2 · speed 6 | `summon` `poison` | 9 | 740g |
| **The Gaff Line**<br>Hooks the target and hauls it to your side, across everything between.<br>*The Crucible's answer to a man who will not come to the door.*<br>`ability_gaff_line` | Damage 12 → 22 | Enemy · reach 5 · 9 stamina · speed 3 | `pierce` `physical` | 5 | 410g |
| **Understudy**<br>Repeats the last physical action your side took. Nothing rehearsed yet.<br>*It watched your hands. It cannot tell you why that works, and it can do it now.*<br>`ability_understudy` | — | Tile · reach 1 · 5 stamina · speed 4 | `physical` | 2 | 165g |

## Consumables

| Item | Stats | Use | Stack | Tags | Rank | Source |
| --- | --- | --- | :--: | --- | :--: | --- |
| **Clearwater Vial**<br>Removes every debuff from yourself.<br>*The apprentice's cure-all: for the troubles you can still lift a hand against.*<br>`consumable_clearwater_vial` | — | Yourself · speed 2 | 9 | `potion` `restorative` | 1 | 30g |
| **Elixir of Heroism**<br>Grants Heroism.<br>*Courage, distilled. The Crucible is careful to sell only the distillate.*<br>`consumable_elixir_of_heroism` | — | Ally · reach 1 · speed 3 | 9 | `potion` `elixir` `restorative` | 6 | 195g |
| **Elixir of the Adept**<br>Grants Arcane Cultivation.<br>*The Arcanum has never once acknowledged that this works. It has never denied it either.*<br>`consumable_elixir_of_the_adept` | — | Ally · reach 1 · speed 3 | 9 | `potion` `elixir` `restorative` | 6 | 195g |
| **Elixir of the Giant**<br>Grants Giant's Vigour.<br>*Ogre marrow, mostly. The Crucible would rather you did not ask which part is 'mostly'.*<br>`consumable_elixir_of_the_giant` | — | Ally · reach 1 · speed 3 | 9 | `potion` `elixir` `restorative` | 7 | 230g |
| **Fire Bomb**<br>Inflicts Burn in area.<br>*The Crucible sells it by the crate. The fire is chemistry, and it does the same to a wizard as to a knight.*<br>`consumable_fire_bomb` | Damage 10 → 20 | Tile · reach 3 · square 1 · 4 stamina · speed 4 | 9 | `fire` | 9 | 295g |
| **Fire Stone**<br>Adjacent weapons and abilities gain fire and inflict Burn. Spent as they are used.<br>*It smoulders whether or not anything is near it. That is the part nobody mentions.*<br>`consumable_fire_stone` | Aura Effect 4 → 14 | — | 9 | `fire` `coating` | 4 | 130g |
| **Flask of Liquid Fire**<br>Leaves Fire in area.<br>*Cheap, loud, and no substitute for a mage. Which the Crucible tells you before it takes your gold.*<br>`consumable_flask_of_liquid_fire` | Damage 12 → 24 | Tile · reach 3 · square 1 · 5 stamina · speed 4 | 9 | `fire` | 9 | 295g |
| **Healing Potion**<br>Restores health.<br>*The Crucible's steadiest seller. Nobody has ever haggled over one twice.*<br>`consumable_healing_potion` | Healing 30 → 60 | Ally · reach 1 · speed 2 | 9 | `potion` `restorative` | 1 | 30g |
| **Mana Potion**<br>Restores mana.<br>*Mana in a bottle, which the Arcanum considers an insult and buys anyway.*<br>`consumable_mana_potion` | Restore 12 → 24 | Ally · reach 1 · speed 2 | 9 | `potion` `restorative` | 1 | 30g |
| **Oil Flask**<br>Inflicts Vulnerable: Fire in area.<br>*The Crucible does not sell you the fire. It sells you the reason the fire works.*<br>`consumable_oil_flask` | — | Tile · reach 3 · square 1 · 5 stamina · speed 4 | 9 | `oil` | 7 | 230g |
| **Panacea**<br>Removes every debuff from an ally.<br>*It washes away what was done to you, and leaves what you did for yourself.*<br>`consumable_panacea` | — | Ally · reach 1 · speed 3 | 9 | `potion` `restorative` | 1 | 30g |
| **Reviving Salts**<br>Revives an adjacent fallen ally at low health, while its body can still be saved.<br>*The Alchemist swears they wake the dead. The Alchemist is, as ever, exaggerating, but only just.*<br>`consumable_reviving_salts` | Revive 25 → 45 | Tile · reach 1 · speed 3 | 9 | `salts` `restorative` | 8 | 265g |
| **Stamina Potion**<br>Restores stamina.<br>*Nothing it buys is unavailable to patience. All of it is unavailable to urgency.*<br>`consumable_stamina_potion` | Restore 25 → 45 | Ally · reach 1 · speed 2 | 9 | `potion` `restorative` | 1 | 30g |
| **Witchlight Flare**<br>Throws a hard light: nothing standing in it can hide from being targeted.<br>*Ground glass, salt, and a grudge. The Crucible mixes them by the crate and asks no questions.*<br>`consumable_witchlight_flare` | — | Tile · reach 4 · square 1 · speed 2 | 3 | `light` | 1 | 30g |

