<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: necromancer -->

# Necromancer items

An **earned subclass**, opened by Mage 5.

> Raises the dead. A foe that falls on the board gets back up fighting on your side, and a corpse you do not raise can be burst where it lies.

**12 items** — [Weapons](#weapons) 1 · [Utility](#utility) 5 · [Abilities](#abilities) 6

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **The Unreturning**<br>Deals damage. A foe it kills leaves a corpse at once and cannot be revived this battle.<br>`weapon_the_unreturning` | Damage 7 → 17 | Enemy · reach 5 · 12 mana · speed 5 | `wand` `dark` `magical` | 5 | Found |

## Utility

| Item | Stats | Use | Traits | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| **Charnel Reliquary**<br>Each body that falls near you raises your Magic Damage this battle.<br>`utility_charnel_reliquary` | Magic Defense 1 | — | **Death's Dividend** — Every real body that falls near you permanently raises your Magic Damage for the battle. | `charm` | 8 | Found | — | — |
| **Marrowlight**<br>Consume 40 mana to rise at full health each time you fall. Every heal aimed at you wounds you instead.<br>`utility_marrowlight` | Max Mana 5 → 15 | — | **Grave-Cold** — Healing does not reach the dead: every heal aimed at this body wounds it instead.<br>**Bone-Knit** — Consume 40 mana when a blow would fell this body, and it stands back up at full health. | `charm` `dark` | 13 | Found | [Tidecaller](Bestiary-Humanoid#tidecaller) | immune to 1 |
| **The Last Sounder**<br>Every corpse nearby stands back up as a cursed wild boar on your side.<br>`utility_the_last_sounder` | — | Tile · reach 3 · square 1 · 12 stamina · speed 6 | — | `horn` `summon` `dark` | 15 | Rift only | [The Unseeing](Bestiary-Beast#the-unseeing) | — |
| **The Overdraft**<br>Abilities cost no mana. Each cast takes that price in health instead.<br>`utility_overdraft` | — | — | — | `charm` | 14 | Found | — | rewrites a rule: manaToHealth |
| **The Second Reading**<br>Every zombie you raised goes back down, and an ally who fell this fight stands up.<br>`utility_second_reading` | Magic Defense 1 | Yourself · 16 mana · speed 7 | — | `signature` `dark` | 5 | Signature relic | — | — |

## Abilities

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Corpse Burst**<br>For each corpse in area consume it. Increase damage by 6 per corpse.<br>`ability_corpse_burst` | Damage 13 → 23 | Tile · reach 5 · square 1 · 16 mana · speed 6 | `dark` `magical` | 11 | 565g |
| **Early Rites**<br>Inflicts Interred on one foe.<br>`ability_early_rites` | — | Enemy · reach 4 · 20 mana · speed 5 | `magical` `dark` | 7 | 390g |
| **Raise Dead**<br>For each corpse in area, summon an allied, uncontrollable zombie.<br>`ability_raise_dead` | — | Tile · reach 3 · square 1 · 16 mana · speed 6 | `dark` `magical` | 5 | 300g |
| **Sever the Thread**<br>Deals damage. A foe it kills leaves a corpse at once and cannot be revived this battle.<br>`ability_sever_the_thread` | Damage 12 → 27 | Enemy · reach 6 · 15 mana · speed 6 | `dark` `magical` | 10 | 520g |
| **Toll the Knell**<br>Inflicts Knell on one foe.<br>`ability_knell` | — | Enemy · reach 5 · 28 mana · speed 6 · wind-up 3 | `magical` `dark` | 13 | 650g |
| **Veil of Night**<br>Leaves Darkness in area.<br>`ability_veil_of_night` | — | Tile · reach 5 · square 1 · 14 mana · speed 5 | `magical` `dark` | 5 | 255g |

