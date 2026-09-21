<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: elementalist -->

# Elementalist items

An **earned subclass**, opened by Mage 3.

> Lays sigils that change spells. A sigil tile reshapes any spell cast beside it, making it twinned, farther, faster or safer.

**13 items** — [Utility](#utility) 8 · [Abilities](#abilities) 5

Rank is the 1–9 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. See [Items](Items) for the whole catalogue.

## Utility

| Item | Stats | Use | Tags | Rank | Source | Notes |
| --- | --- | --- | --- | :--: | --- | --- |
| **Careful Sigil**<br>Adjacent magic spares your own side. Though not the ground it leaves behind.<br>*The Arcanum grades third-years on it. Nobody is graded on the floor.*<br>`utility_careful_sigil` | Skill 2 | — | `arcane` `sigil` | 3 | Found | — |
| **Cinderstride Boots**<br>Sets the tile you step off alight.<br>*The Collegium files them under 'walking hazard' and means it in both senses.*<br>`utility_cinderstride_boots` | Movement 1 | — | `boots` `fire` | 3 | Found | — |
| **Distant Sigil**<br>Adjacent magic reaches further.<br>*First-year work. The Arcanum sets it as an exercise and sells it as a relic.*<br>`utility_distant_sigil` | Aura Range 1 → 3<br>Magic Damage 1 | — | `arcane` `sigil` | 3 | Found | — |
| **Quickened Sigil**<br>Adjacent magic costs less time. The caster comes back around sooner.<br>*The incantation is the same length. She has simply stopped waiting for it to finish.*<br>`utility_quickened_sigil` | Aura Tempo -1 → -4<br>Speed 2 | — | `arcane` `sigil` | 3 | Found | — |
| **The Ninth Sigil**<br>Copies every working you have laid beneath every foe on the field.<br>*Eight of them wait where he cut them. The ninth is the one that goes looking.*<br>`utility_ninth_sigil` | Magic Damage 3 | Yourself · 14 mana · speed 6 | `signature` `arcane` | 3 | Signature relic | — |
| **The Overreach**<br>Raises magic damage by 3. Every cast costs 3 more mana.<br>*A focus ground a shade too fine, so it takes more to fill and gives more back.*<br>`utility_overreach` | Magic Damage 3 | — | `charm` | 6 | Found | rewrites a rule: manaSurcharge |
| **Tidewalker Boots**<br>Leaves Rain on every tile you step off; crossers are left Wet.<br>*The first mage to wear them drowned no one. The second brought a friend who knew Jolt.*<br>`utility_tidewalker_boots` | Movement 1 | — | `boots` `water` | 3 | Found | — |
| **Twinned Sigil**<br>Adjacent single-target magic also strikes one foe beside its target.<br>*Two is not twice as hard as one. That is the part the Arcanum finds indecent.*<br>`utility_twinned_sigil` | Magic Damage 2 | — | `arcane` `sigil` | 4 | Found | — |

## Abilities

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Blizzard**<br>Inflicts Frozen in area.<br>*A storm does not check whose line it is falling on. Neither does the mage who called it.*<br>`ability_blizzard` | Damage 16 → 26 | Tile · reach 3 · square 1 · 16 mana · speed 5 · wind-up 6 | `ice` `magical` | 8 | 660g |
| **Graven Circle**<br>Cuts sigils around you. While you stand within, your abilities and steps cost less time.<br>*It is not a shelter. Anyone may walk in. It simply will not do a thing for them.*<br>`ability_graven_circle` | — | Centred on you · square 1 · 10 mana · speed 5 | `magical` `arcane` | 3 | 165g |
| **Meteor Storm**<br>Calls six meteors onto random tiles in area, each bursting over a 3x3 and leaving Fire.<br>*You choose the zone. The sky chooses the tiles, and the sky is not consulted twice.*<br>`ability_meteor_storm` | Damage 14 → 24 | Tile · reach 4 · square 3 · 22 mana · speed 7 · wind-up 8 | `fire` `magical` | 8 | 660g |
| **The Answering Din**<br>Sends a shock through the ground. Increase damage by 3 per extra body caught.<br>*One man hears a knock. Six hear an argument. The Arcanum finds this very funny.*<br>`ability_answering_din` | Damage 16 → 26 | Centred on you · square 2 · 16 mana · speed 4 | `earth` `impact` `magical` | 8 | 660g |
| **Thunder Storm**<br>Inflicts Stun in area.<br>*Rain first. The Arcanum will not remind you, and will notice that you forgot.*<br>`ability_thunder_storm` | Damage 16 → 26 | Tile · reach 3 · square 1 · 16 mana · speed 5 · wind-up 6 | `lightning` `magical` | 8 | 660g |

