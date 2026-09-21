<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: sentinel -->

# Sentinel items

An **earned subclass**, opened by Knight 4.

> Takes the hits meant for someone else. Attacks aimed at an adjacent ally are redirected onto you instead.

**9 items** — [Armor](#armor) 2 · [Utility](#utility) 3 · [Abilities](#abilities) 4

Rank is the 1–9 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. See [Items](Items) for the whole catalogue.

## Armor

| Item | Stats | Use | Traits | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| **The Standing Debt**<br>Grants bonus defense, and replaces Wait with Defend.<br>*She does not offer. She simply stands where the answer has to go through.*<br>`armor_standing_debt` | Defense 3 → 13<br>Brace 5 → 15<br>Movement -1 | Yourself · 12 stamina · speed 5 | — | `signature` `shield` | 4 | Signature relic |
| **Warden's Oath**<br>Takes the first hit each turn on an adjacent ally in their place.<br>*The Bastion will sell the vow to anyone. Keeping it is not included in the price.*<br>`armor_wardens_oath` | Defense 6 → 16<br>Movement -1<br>Resist physical 2 | — | **Oathward** — The first hit each turn on an adjacent ally is taken by you instead. | `plate` | 5 | Found |

## Utility

| Item | Stats | Use | Traits | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| **The Held Line**<br>Raises defense by 3 while an ally is adjacent. Lowers it by 3 while none is.<br>*Written out, countersigned, and folded to the size of a palm. It has not changed in eleven years.*<br>`utility_held_line` | — | — | **Formation Fighter** — Gains defense for each ally standing beside it, as the line forms and as it breaks.<br>**Standing Order** — Fights with less defense while no ally stands beside it. | `trinket` | 6 | Found |
| **The Lent Aegis**<br>Braces an ally by stripping the bearer's own guard for as long as it holds.<br>*The Bastion's third oath, and the one nobody quotes: what I am wearing is not mine.*<br>`utility_lent_aegis` | Defense -1<br>Magic Defense 2 | Ally · reach 4 · 8 stamina · speed 3 | — | `structure` | 4 | Found |
| **Unyielding Seal**<br>Spend mana to shrug off any debuff the moment it lands.<br>*Pressed once, filed twice, and never read again. The order stands because nobody may unmake it.*<br>`utility_unyielding_seal` | Magic Defense 2 | — | **Unyielding** — Spend mana to shrug off any debuff the moment it lands. No cooldown. Only the pool. | `charm` | 4 | Found |

## Abilities

| Item | Use | Tags | Rank | Source |
| --- | --- | --- | :--: | --- |
| **Safeguard**<br>Trade places with an ally. Both of you brace, by a share of your own defense.<br>*Move. No. Move where I am. That part is not the favour.*<br>`ability_safeguard` | Ally · reach 2 · 7 stamina · speed 5 | `impact` | 5 | 410g |
| **Shared Burden**<br>Bonds an ally: half of every wound they take is borne by you instead, wherever you stand.<br>*The oath does not say 'if I am beside you'. She has read it more carefully than most.*<br>`ability_shared_burden` | unit · reach 3 · 10 stamina · speed 4 | `impact` | 4 | 330g |
| **Single Combat**<br>Inflicts Duelbound on the caster and a foe.<br>*Name, rank, and the ground. The rest of the field is asked, politely, to look elsewhere.*<br>`ability_single_combat` | Enemy · reach 3 · 10 stamina · speed 3 | `physical` | 7 | 575g |
| **Straw Sentry**<br>Plants a lifeless dummy and inflicts Taunt on nearby foes, onto it instead of you.<br>*It cannot fight, cannot move, and cannot be reasoned with. Two of those are shared with the men attacking it.*<br>`ability_straw_sentry` | Tile · reach 3 · 10 stamina · speed 5 | `decoy` `taunt` | 9 | 740g |

