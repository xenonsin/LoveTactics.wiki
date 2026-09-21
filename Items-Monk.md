<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: monk -->

# Monk items

An **earned subclass**, opened by Priest 4.

> Fights unarmed and banks the hits. Every strike stores chi, and the whole bank is spent at once on a single heavy blow.

**11 items** — [Utility](#utility) 7 · [Abilities](#abilities) 4

Rank is the 1–9 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. See [Items](Items) for the whole catalogue.

## Utility

| Item | Stats | Use | Tags | Rank | Source | Notes |
| --- | --- | --- | --- | :--: | --- | --- |
| **Centering Charm**<br>Replaces Wait with Gather: end your turn to coil and gain Empowered.<br>*A breath held is a blow saved. The Cathedral's fighting monks keep no other secret.*<br>`utility_centering_charm` | Gather Power 4 → 14<br>Skill 2 | — | `fist` | 5 | Found | — |
| **Drunken Fist**<br>Adds damage to bare-handed strikes while Drunk. Does nothing while sober.<br>*A gambler's charm, sold by a priest who has made his peace with the arrangement.*<br>`utility_drunken_fist` | Fist Drunk Damage 6 → 16<br>Luck 2 | — | `fist` | 4 | Found | — |
| **Iron Fist**<br>Adds damage to bare-handed strikes. Does nothing for a weapon.<br>*Hands hardened past a weapon's need. The Cathedral does not ask how, and is not told.*<br>`utility_iron_fist` | Fist Damage 4 → 14<br>Defense 1 | — | `fist` | 4 | Found | — |
| **Shadow Fist**<br>Bare-handed strikes reach one tile farther. Does nothing for a weapon.<br>*An arm does not do that. The Cathedral's monks decline to discuss which part is the arm.*<br>`utility_shadow_fist` | Fist Range 1 → 2<br>Movement 1 | — | `fist` | 4 | Found | — |
| **Swift Fist**<br>Bare-handed strikes land twice. Does nothing for a weapon.<br>*Two blows in the time of one, which the monks insist is only practice.*<br>`utility_swift_fist` | Fist Hits 1 → 2<br>Speed 2 | — | `fist` | 4 | Found | — |
| **The Held Breath**<br>Pins your health at 1. Raises both armours by 1 for every 4 maximum health you are missing.<br>*A cord knotted twice at the throat. Whoever wears it speaks in short sentences.*<br>`utility_held_breath` | — | — | `charm` | 8 | Found | rewrites a rule: pinHealth |
| **The Unheld Hand**<br>Restores every point of chi you have spent this fight.<br>*The hand that holds nothing is the one with something left in it.*<br>`utility_unheld_hand` | Magic Damage 1 | Yourself · 6 stamina · speed 4 | `signature` `physical` | 4 | Signature relic | — |

## Abilities

| Item | Stats | Use | Traits | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| **Asura Strike**<br>Consume all your chi in one blow. Increase damage by 6 per chi.<br>*He had been counting since the door closed. He stopped counting.*<br>`ability_asura_strike` | Damage 10 → 20 | Enemy · reach 1 · 10 stamina · speed 7 | — | `fist` `physical` | 4 | 330g |
| **Binding Grace**<br>Applies Magic Denied and Disarm.<br>*The Cathedral has never regarded the second clause as a price. It regards it as the point.*<br>`ability_binding_grace` | — | Ally · reach 4 · 13 mana · speed 3 | — | `holy` `magical` | 8 | 660g |
| **Flurry**<br>Throws three bare-handed strikes in one motion. Consume 3 chi.<br>*The Cathedral counts prayers. The ascetic counts knuckles, and arrives at the same number.*<br>`ability_flurry` | — | Enemy · reach 1 · 6 stamina · speed 5 | — | `fist` `physical` | 9 | 740g |
| **Keen Senses**<br>On being attacked: strike first before the blow lands.<br>*The choice of when to stop countering is never offered. It was made when you walked into range.*<br>`ability_keen_senses` | — | — | **Keen Senses** — You feel the attack coming and strike first, spending a swing's stamina. Kill them and the blow never lands. | `holy` `reaction` | 5 | 410g |

