<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: necromancer -->

# Necromancer items

An **earned subclass**, opened by Mage 5.

> Raises the dead. A foe that falls on the board gets back up fighting on your side, and a corpse you do not raise can be burst where it lies.

**17 items** — [Weapons](#weapons) 1 · [Utility](#utility) 7 · [Abilities](#abilities) 9

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | --- |
| <a name="weapon_the_unreturning" id="weapon_the_unreturning"></a>**The Unreturning**<br>Deals damage. A foe it kills leaves a corpse at once and cannot be revived this battle.<br>`weapon_the_unreturning` | Damage 7 → 17 | Enemy · reach 5 · 12 mana · speed 5 | `wand` `dark` `magical` | 5 | Found | [Orc Necromancer](Adventurers#necromancer) *(carried)* |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_box_of_grave_earth" id="utility_box_of_grave_earth"></a>**Box of Grave-Earth**<br>The first time you'd be downed each fight, turn to mist instead and re-form where you began at 30% health next turn.<br>`utility_box_of_grave_earth` | — | — | **Box of Grave-Earth** — Once a fight, instead of being downed, drift as mist to your starting tile. Re-form there next turn at 30% health. | — | `trinket` | 7 | Rift only | [The Sire](Bestiary-Undead#the-sire) | — |
| <a name="utility_charnel_reliquary" id="utility_charnel_reliquary"></a>**Charnel Reliquary**<br>Each body that falls near you raises your Magic Damage. Corpse Burst deals 3 more per corpse it consumes.<br>`utility_charnel_reliquary` | Magic Defense 1 | — | **Death's Dividend** — Every real body that falls near you permanently raises your Magic Damage for the battle.<br>**Charnel Tithe** — Each corpse your Corpse Burst consumes adds 3 more damage. | — | `charm` | 8 | Found | [Orc Necromancer](Adventurers#necromancer) *(carried)* | — |
| <a name="utility_marrowlight" id="utility_marrowlight"></a>**Marrowlight**<br>Consume 40 mana to rise at full health each time you fall. Every heal aimed at you wounds you instead.<br>`utility_marrowlight` | Max Mana 5 → 15 | — | **Grave-Cold** — Healing does not reach the dead: every heal aimed at this body wounds it instead.<br>**Bone-Knit** — Consume 40 mana when a blow would fell this body, and it stands back up at full health. | [Bleed](Statuses#status_bleed) | `charm` `dark` | 13 | Found | • [Barrow Lord](Bestiary-Undead#barrow-lord)<br>• [Tidecaller](Bestiary-Humanoid#tidecaller) | immune to [Bleed](Statuses#status_bleed) |
| <a name="utility_nightmare_lantern" id="utility_nightmare_lantern"></a>**Nightmare Lantern**<br>While a foe sleeps, a shade of it fights for you. It is gone when the foe wakes.<br>`utility_nightmare_lantern` | — | — | **What the Sleepers Dream** — Each round, every sleeping foe dreams a shade of itself onto your side. It lasts until the sleeper wakes. | — | `charm` `dark` | 10 | Rift only | **[Desidia, the Dreamer](Bestiary-Humanoid#desidia-the-dreamer)**<br>Sloth general, #3 in the queue | cannot be stolen |
| <a name="utility_the_last_sounder" id="utility_the_last_sounder"></a>**The Last Sounder**<br>Every corpse nearby stands back up as a cursed wild boar on your side.<br>`utility_the_last_sounder` | — | Tile · reach 3 · square 1 · 12 stamina · speed 6 | — | — | `horn` `summon` `dark` | 15 | Rift only | [The Unseeing](Bestiary-Beast#the-unseeing) | — |
| <a name="utility_overdraft" id="utility_overdraft"></a>**The Overdraft**<br>Abilities cost no mana. Each cast takes that price in health instead.<br>`utility_overdraft` | — | — | — | — | `charm` | 14 | Found | [Hemomancer](Bestiary-Undead#hemomancer) *(carried)* | rewrites a rule: manaToHealth |
| <a name="utility_second_reading" id="utility_second_reading"></a>**The Second Reading**<br>Every zombie you raised goes back down, and an ally who fell this fight stands up.<br>`utility_second_reading` | Magic Defense 1 | Yourself · 16 mana · speed 7 | — | — | `signature` `dark` | 5 | Signature relic | — | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_corpse_burst" id="ability_corpse_burst"></a>**Corpse Burst**<br>For each corpse in area consume it. Increase damage by 6 per corpse.<br>`ability_corpse_burst` | Damage 13 → 23 | Tile · reach 5 · square 1 · 16 mana · speed 6 | — | `dark` `magical` | 11 | 565g | — |
| <a name="ability_early_rites" id="ability_early_rites"></a>**Early Rites**<br>Inflicts Interred on one foe.<br>`ability_early_rites` | — | Enemy · reach 4 · 20 mana · speed 5 | [Interred](Statuses#status_interred) | `magical` `dark` | 7 | 390g | — |
| <a name="ability_foreclosure" id="ability_foreclosure"></a>**Foreclosure**<br>After a turn's wind-up, deals heavy dark damage. A foe it fells rises as a skeleton on your side.<br>`ability_foreclosure` | Damage 24 → 40 | Enemy · reach 4 · 30 mana · speed 6 · wind-up 5 | — | `dark` `magical` | 5 | Rift only | **[Vesh, the Hollow King](Bestiary-Undead#vesh-the-hollow-king)**<br>Greed lieutenant, #2 in the queue |
| <a name="ability_raise_dead" id="ability_raise_dead"></a>**Raise Dead**<br>For each corpse in area, summon an allied, uncontrollable zombie.<br>`ability_raise_dead` | — | Tile · reach 3 · square 1 · 16 mana · speed 6 | — | `dark` `magical` | 5 | 300g | — |
| <a name="ability_raise_the_owing" id="ability_raise_the_owing"></a>**Raise the Owing**<br>Raises a corpse as a skeleton of itself on your side. Reserves a quarter of your max mana.<br>`ability_raise_the_owing` | — | Tile · reach 3 · speed 6 | — | `dark` `summon` | 5 | Rift only | **[Vesh, the Hollow King](Bestiary-Undead#vesh-the-hollow-king)**<br>Greed lieutenant, #3 in the queue |
| <a name="ability_second_helping" id="ability_second_helping"></a>**Second Helping**<br>Devour a fallen body beside you: gain 2 meals (+2 damage, +2 defense, -1 movement). Full, you cannot be moved.<br>`ability_second_helping` | — | Tile · reach 1 · 8 mana · speed 4 | [Full](Statuses#status_full) | `dark` `magical` | 5 | Rift only | — |
| <a name="ability_sever_the_thread" id="ability_sever_the_thread"></a>**Sever the Thread**<br>Deals damage. A foe it kills leaves a corpse at once and cannot be revived this battle.<br>`ability_sever_the_thread` | Damage 12 → 27 | Enemy · reach 6 · 15 mana · speed 6 | — | `dark` `magical` | 10 | 520g | — |
| <a name="ability_knell" id="ability_knell"></a>**Toll the Knell**<br>Inflicts Knell on one foe.<br>`ability_knell` | — | Enemy · reach 5 · 28 mana · speed 6 · wind-up 3 | [Knell](Statuses#status_knell) | `magical` `dark` | 13 | 650g | — |
| <a name="ability_veil_of_night" id="ability_veil_of_night"></a>**Veil of Night**<br>Leaves Darkness in area.<br>`ability_veil_of_night` | — | Tile · reach 5 · square 1 · 14 mana · speed 5 | — | `magical` `dark` | 5 | 255g | — |

