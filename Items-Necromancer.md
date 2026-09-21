<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: necromancer -->

# Necromancer items

An **earned subclass**, opened by Mage 4.

> Raises the dead. A foe that falls on the board gets back up fighting on your side, and a corpse you do not raise can be burst where it lies.

**12 items** — [Weapons](#weapons) 1 · [Utility](#utility) 5 · [Abilities](#abilities) 6

Rank is the 1–9 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. See [Items](Items) for the whole catalogue.

## Weapons

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **The Unreturning**<br>Deals damage. A foe it kills leaves a corpse at once and cannot be revived this battle.<br>*The Arcanum does not call it cruel. It calls it tidy: a death that files itself.*<br>`weapon_the_unreturning` | Damage 8 → 18 | Enemy · reach 5 · 12 mana · speed 5 | `wand` `dark` `magical` | 4 | Found |

## Utility

| Item | Stats | Use | Traits | Tags | Rank | Source | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| **Charnel Reliquary**<br>Each body that falls near you raises your Magic Damage this battle.<br>*Every grave is a lesson, the Arcanum notes, and it charges tuition for the ones it keeps.*<br>`utility_charnel_reliquary` | Magic Defense 1 | — | **Death's Dividend** — Every real body that falls near you permanently raises your Magic Damage for the battle. | `charm` | 4 | Found | — |
| **Marrowlight**<br>Consume 40 mana to rise at full health each time you fall. Every heal aimed at you wounds you instead.<br>*The rite takes about a minute and the flesh about a day. He said the second part was optional and then would not say for whom.*<br>`utility_marrowlight` | Max Mana 5 → 15 | — | **Grave-Cold** — Healing does not reach the dead: every heal aimed at this body wounds it instead.<br>**Bone-Knit** — Consume 40 mana when a blow would fell this body, and it stands back up at full health. | `charm` `dark` | 6 | Found | immune to 1 |
| **The Last Sounder**<br>Every corpse nearby stands back up as a cursed wild boar on your side.<br>*The Warren's word for a group of them. Nobody asked what the last one was counting.*<br>`utility_the_last_sounder` | — | Tile · reach 3 · square 1 · 12 stamina · speed 6 | — | `horn` `summon` `dark` | 8 | Rift only | — |
| **The Overdraft**<br>Abilities cost no mana. Each cast takes that price in health instead.<br>*A tally board with two columns, and only one of them has ever been written in.*<br>`utility_overdraft` | — | — | — | `charm` | 8 | Found | rewrites a rule: manaToHealth |
| **The Second Reading**<br>Every zombie you raised goes back down, and an ally who fell this fight stands up.<br>*The first reading was for the dead. This one is for somebody he would rather have kept.*<br>`utility_second_reading` | Magic Defense 1 | Yourself · 16 mana · speed 7 | — | `signature` `dark` | 4 | Signature relic | — |

## Abilities

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Corpse Burst**<br>For each corpse in area consume it. Increase damage by 6 per corpse.<br>*The Arcanum keeps a ledger of what a body is worth. It turns out to be worth roughly one more body.*<br>`ability_corpse_burst` | Damage 12 → 22 | Tile · reach 5 · square 1 · 16 mana · speed 6 | `dark` `magical` | 7 | 575g |
| **Early Rites**<br>Inflicts Interred on one foe.<br>*She read the office over him with the ink still wet. He objected. The ledger did not.*<br>`ability_early_rites` | — | Enemy · reach 4 · 20 mana · speed 5 | `magical` `dark` | 4 | 245g |
| **Raise Dead**<br>For each corpse in area, summon an allied, uncontrollable zombie.<br>*Hold it until the field is bloodied. The Arcanum notes there is no lecture attached.*<br>`ability_raise_dead` | — | Tile · reach 3 · square 1 · 16 mana · speed 6 | `dark` `magical` | 6 | 495g |
| **Sever the Thread**<br>Deals damage. A foe it kills leaves a corpse at once and cannot be revived this battle.<br>*There is a thread. The Arcanum teaches which one, and then teaches that it is only a thread.*<br>`ability_sever_the_thread` | Damage 9 → 24 | Enemy · reach 6 · 15 mana · speed 6 | `dark` `magical` | 4 | 245g |
| **Toll the Knell**<br>Inflicts Knell on one foe.<br>*He did not do anything to her. He simply said when, and was not contradicted.*<br>`ability_knell` | — | Enemy · reach 5 · 28 mana · speed 6 · wind-up 3 | `magical` `dark` | 7 | 575g |
| **Veil of Night**<br>Leaves Darkness in area.<br>*It is not a shadow. A shadow is what light leaves behind, and there is nothing behind this.*<br>`ability_veil_of_night` | — | Tile · reach 5 · square 1 · 14 mana · speed 5 | `magical` `dark` | 4 | 165g |

