<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: barbarian -->

# Barbarian items

An **earned subclass**, opened by Fighter 4.

> Hits harder the worse you are hurt. Damage climbs as your own health falls, and the heaviest strikes cost health to swing.

**12 items** — [Armor](#armor) 1 · [Utility](#utility) 7 · [Abilities](#abilities) 4

Rank is the 1–9 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. See [Items](Items) for the whole catalogue.

## Armor

| Item | Stats | Traits | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **The Unspent Heart**<br>Heals its wearer hard while untouched; any wound stops it for several turns.<br>*The Crucible sold it as salvage and did not say salvage of what.*<br>`armor_unspent_heart` | Defense 2 → 12<br>Health 10 → 30<br>Movement -2 | **Unspent Heart** — Heals while untouched. Any wound shuts it for 25 ticks. | `heavy` | 5 | Found |

## Utility

| Item | Stats | Use | Traits | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| **Adrenaline**<br>Every blow you take pulls your next turn sooner.<br>*Wrath is a kind of speed. Armour it away until nothing lands and you have bought a belt that does nothing.*<br>`utility_adrenal_surge` | Speed 2 | — | **Adrenal Surge** — Taking a hit pulls your next turn sooner. The beating is the approach. | `belt` | 4 | Found |
| **Bloodlock Bracing**<br>Reserves health to raise your Defense and Magic Defense.<br>*Pit-fighters learn to fight half-drowned in their own held blood. The life you keep in is the wall the crowd never sees.*<br>`utility_bloodlock_bracing` | Defense 3 → 13<br>Magic Defense 3 → 13 | — | — | `charm` | 4 | Found |
| **Butcher's Tally**<br>Increase damage by 2 per death on the field, either side, up to 5 deaths this battle.<br>*The stable hands cut a notch per body. They have never once asked whose.*<br>`utility_butchers_tally` | Defense 1 | — | **Blood Fever** — Every body that hits the ground, on either side, permanently raises your Damage this battle. | `charm` | 4 | Found |
| **The Keen Edge**<br>Raises damage by 3. Lowers defense by 3.<br>*A strop and a tin of green paste, and a habit of walking off to use them before anyone sits down.*<br>`utility_keen_edge` | Defense -3<br>Damage 3 | — | — | `trinket` | 6 | Found |
| **The Red Account**<br>Casts Fury, and stores a blow worth one attack for every 1% of your health already spent.<br>*He does not count what is left. He counts what is owed, and he collects it himself.*<br>`utility_red_account` | Defense -1<br>Damage 3 | Yourself · 8 stamina · speed 5 | — | `signature` `physical` | 4 | Signature relic |
| **The Red Thirst**<br>Grants the bearer The Red Thirst.<br>*The Colosseum pours it, watches, and writes the number down. It has never sold one twice to the same fighter.*<br>`utility_red_thirst` | Damage 2 | Yourself · 12 stamina · speed 2 | — | `dark` | 4 | Found |
| **Vampiric Strike**<br>Adjacent weapons heal you on the damage they deal.<br>*Put a blade beside it, or three. Each swing heals what the last one cost you.*<br>`utility_vampiric_strike` | Defense 1<br>Lifesteal 0.5 | — | — | `charm` | 4 | Found |

## Abilities

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Desperate Strike**<br>Increase damage by 1% per 1% of missing health.<br>*The Colosseum noticed the pattern long before it thought to sell it back to you.*<br>`ability_desperate_strike` | Damage 7 → 17 | Enemy · reach 1 · 8 stamina · speed 4 | `slash` `physical` | 4 | 165g |
| **Fury**<br>Drops you to 1 health and makes you unkillable, then heals half the damage you dealt.<br>*Burn the candle at both ends. The more you spend, the more comes back. If you last long enough to collect.*<br>`ability_fury` | — | Yourself · 10 stamina · speed 5 | `physical` | 6 | 495g |
| **Reckless Stance**<br>Applies Reckless.<br>*There is a way of fighting that assumes you will still be alive at the end of it. This is the other one.*<br>`ability_reckless_stance` | — | Yourself · 4 stamina · speed 2 | `impact` | 7 | 575g |
| **The Culling Stroke**<br>Kills outright below a health threshold, and a kill hands the turn straight back.<br>*The crowd does not cheer the first one. They have worked out what the first one means.*<br>`ability_culling_stroke` | Damage 7 → 17 | Enemy · reach 1 · 8 stamina · speed 3 | `slash` `physical` | 4 | 165g |

