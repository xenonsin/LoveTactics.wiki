<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: elementalist -->

# Elementalist items

An **earned subclass**, opened by Mage 3.

> Lays sigils that change spells. A sigil tile reshapes any spell cast beside it, making it twinned, farther, faster or safer.

**19 items** — [Utility](#utility) 12 · [Abilities](#abilities) 7

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_borrowed_eyes" id="utility_borrowed_eyes"></a>**Borrowed Eyes**<br>Cannot be Blinded. At the start of your turn, every Invisible foe within 4 is Limned.<br>`utility_borrowed_eyes` | — | — | **Borrowed Eyes** — At the start of the fight and the end of your turn, every Invisible foe within 4 is Limned. | [Blind](Statuses#status_blind)<br>[Invisible](Statuses#status_invisible)<br>[Limned](Statuses#status_limned) | `charm` | 8 | Rift only | • [Hornless Twin](Bestiary-Humanoid#hornless-twin)<br>• [Ophan](Bestiary-Humanoid#ophan) *(carried)* | immune to [Blind](Statuses#status_blind) |
| <a name="utility_careful_sigil" id="utility_careful_sigil"></a>**Careful Sigil**<br>Adjacent magic spares your own side. Though not the ground it leaves behind.<br>`utility_careful_sigil` | Skill 2 | — | — | — | `arcane` `sigil` | 6 | Found | — | — |
| <a name="utility_cinderstride_boots" id="utility_cinderstride_boots"></a>**Cinderstride Boots**<br>Sets the tile you step off alight.<br>`utility_cinderstride_boots` | Movement 1 | — | — | — | `boots` `fire` | 6 | Found | — | — |
| <a name="utility_distant_sigil" id="utility_distant_sigil"></a>**Distant Sigil**<br>Adjacent magic reaches further.<br>`utility_distant_sigil` | Aura Range 1 → 3<br>Magic Damage 1 | — | — | — | `arcane` `sigil` | 6 | Found | [Elf Elementalist](Adventurers#elementalist) *(carried)* | — |
| <a name="utility_heart_of_the_wildfire" id="utility_heart_of_the_wildfire"></a>**Heart of the Wildfire**<br>At the end of your turn, fire within 2 of you spreads one tile into plain ground.<br>`utility_heart_of_the_wildfire` | — | — | **Wildfire** — At the end of your turn, fire within 2 of you spreads one tile into plain ground. | — | `fire` | 7 | Rift only | [Blaze](Bestiary-Elemental#blaze) | — |
| <a name="utility_ifrits_coal" id="utility_ifrits_coal"></a>**Ifrit's Coal**<br>Your fire spells set the target's tile alight.<br>`utility_ifrits_coal` | — | — | **Ifrit's Coal** — Your fire spells set the target's tile alight. | — | `charm` | 13 | Rift only | [Ifrit](Bestiary-Elemental#ifrit) | — |
| <a name="utility_quickened_sigil" id="utility_quickened_sigil"></a>**Quickened Sigil**<br>Adjacent magic costs less time. The caster comes back around sooner.<br>`utility_quickened_sigil` | Aura Tempo -1 → -4<br>Speed 2 | — | — | — | `arcane` `sigil` | 6 | Found | — | — |
| <a name="utility_ninth_sigil" id="utility_ninth_sigil"></a>**The Ninth Sigil**<br>Copies every working you have laid beneath every foe on the field.<br>`utility_ninth_sigil` | Magic Damage 3 | Yourself · 14 mana · speed 6 | — | — | `signature` `arcane` | 3 | Signature relic | — | — |
| <a name="utility_overreach" id="utility_overreach"></a>**The Overreach**<br>Raises magic damage by 3. Every cast costs 3 more mana.<br>`utility_overreach` | Magic Damage 3 | — | — | — | `charm` | 12 | Found | — | rewrites a rule: manaSurcharge |
| <a name="utility_tidewalker_boots" id="utility_tidewalker_boots"></a>**Tidewalker Boots**<br>Leaves Rain on every tile you step off; crossers are left Wet.<br>`utility_tidewalker_boots` | Movement 1 | — | — | — | `boots` `water` | 6 | Found | — | — |
| <a name="utility_twinned_sigil" id="utility_twinned_sigil"></a>**Twinned Sigil**<br>Adjacent single-target magic also strikes one foe beside its target.<br>`utility_twinned_sigil` | Magic Damage 2 | — | — | — | `arcane` `sigil` | 7 | Found | [Elf Elementalist](Adventurers#elementalist) *(carried)* | — |
| <a name="utility_white_silence" id="utility_white_silence"></a>**White Silence**<br>Foes within 3 that end a turn without moving gain Drowsy. At 3 Drowsy they fall Asleep.<br>`utility_white_silence` | — | — | **Snow-Sleep** — A foe that ends its turn within 3 without having moved gains Drowsy. At 3 Drowsy it falls Asleep. | [Drowsy](Statuses#status_drowsy) | `charm` `ice` | 9 | Rift only | [Yuki-onna](Bestiary-Humanoid#yuki-onna) | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="ability_blizzard" id="ability_blizzard"></a>**Blizzard**<br>Inflicts Frozen in area.<br>`ability_blizzard` | Damage 16 → 26 | Tile · reach 3 · square 1 · 16 mana · speed 5 · wind-up 6 | [Frozen](Statuses#status_freeze) | `ice` `magical` | 15 | 740g | — | — |
| <a name="ability_cocytus_wing" id="ability_cocytus_wing"></a>**Cocytus Wing**<br>Freeze the tiles in a ring around you: Black Ice for 3 turns.<br>`ability_cocytus_wing` | — | Centred on you · square 1 · 10 mana · speed 4 | — | `magical` `ice` | 13 | Rift only | **[Superbia, the Morning Star](Bestiary-Humanoid#superbia-the-morning-star)**<br>Pride general, #5 in the queue | — |
| <a name="ability_graven_circle" id="ability_graven_circle"></a>**Graven Circle**<br>Cuts sigils around you. While you stand within, your abilities and steps cost less time.<br>`ability_graven_circle` | — | Centred on you · square 1 · 10 mana · speed 5 | — | `magical` `arcane` | 4 | 255g | — | — |
| <a name="ability_meteor_storm" id="ability_meteor_storm"></a>**Meteor Storm**<br>Calls six meteors onto random tiles in area, each bursting over a 3x3 and leaving Fire.<br>`ability_meteor_storm` | Damage 13 → 23 | Tile · reach 4 · square 3 · 22 mana · speed 7 · wind-up 8 | — | `fire` `magical` | 11 | 565g | — | — |
| <a name="ability_answering_din" id="ability_answering_din"></a>**The Answering Din**<br>Sends a shock through the ground. Increase damage by 3 per extra body caught.<br>`ability_answering_din` | Damage 11 → 21 | Centred on you · square 2 · 16 mana · speed 4 | — | `earth` `impact` `magical` | 8 | 430g | — | — |
| <a name="ability_thunder_storm" id="ability_thunder_storm"></a>**Thunder Storm**<br>Inflicts Stun in area.<br>`ability_thunder_storm` | Damage 16 → 26 | Tile · reach 3 · square 1 · 16 mana · speed 5 · wind-up 6 | [Stun](Statuses#status_stun) | `lightning` `magical` | 13 | 650g | — | — |
| <a name="ability_undertow" id="ability_undertow"></a>**Undertow**<br>Mark a 3×3. At the start of your next turn it erupts: damage, everyone in it shoved out, and it becomes quicksand.<br>`ability_undertow` | Damage 13 → 23 | Tile · reach 4 · square 1 · 14 mana · speed 5 · wind-up 5 | — | `earth` `magical` `relic` | 11 | Rift only | **[Leviathan](Bestiary-Demon#leviathan)**<br>Envy lieutenant, #1 in the queue | cannot be stolen |

