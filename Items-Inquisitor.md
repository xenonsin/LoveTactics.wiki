<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: inquisitor -->

# Inquisitor items

An **earned crossing**, opened by Priest 9 and Rogue 9.

> Marks a foe and executes it. The mark strips their blessings, and the strike that follows lands as holy damage.

**16 items** — [Weapons](#weapons) 1 · [Utility](#utility) 8 · [Abilities](#abilities) 7

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="weapon_confessors_needle" id="weapon_confessors_needle"></a>**Confessor's Needle**<br>Inflicts Bleed. Executes a foe under a tenth of its health, or a Marked one under a third.<br>`weapon_confessors_needle` | Damage 14 → 24 | Enemy · reach 1 · 5 stamina · speed 2 | [Bleed](Statuses#status_bleed)<br>[Mark](Statuses#status_mark) | `dagger` `pierce` `physical` `holy` `melee` | 13 | Found | [Human Inquisitor](Adventurers#inquisitor) *(carried)* |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_beggars_bowl" id="utility_beggars_bowl"></a>**Beggar's Bowl**<br>Increase damage by 4 if the target's stamina is 0. Increase damage by 4 if the target's mana is 0.<br>`utility_beggars_bowl` | Magic Defense 2 → 12 | — | **Beggar's Due** — Increase damage by 4 if the target's stamina is 0. Increase damage by 4 if the target's mana is 0. | — | `relic` | 9 | Rift only | **[Lamia](Bestiary-Demon#lamia)**<br>Lust lieutenant, #1 in the queue | cannot be stolen |
| <a name="utility_crown_of_thorns" id="utility_crown_of_thorns"></a>**Crown of Thorns**<br>Foes within 2 of you lose a tenth of their max health each time they use an ability.<br>`utility_crown_of_thorns` | — | — | **Crown of Thorns** — Foes within 2 of you lose a tenth of their max health each time they use an ability. | — | `charm` | 15 | Rift only | — | — |
| <a name="utility_iron_thread" id="utility_iron_thread"></a>**Iron Thread**<br>You cannot be Blinded, and Invisible foes within 2 of you are Limned.<br>`utility_iron_thread` | — | — | **Iron Thread** — Foes within 2 of you are Limned. | [Blind](Statuses#status_blind) | `charm` | 12 | Rift only | [Sewn-Eyed Penitent](Bestiary-Undead#sewn-eyed-penitent) | immune to [Blind](Statuses#status_blind) |
| <a name="utility_meridian_charm" id="utility_meridian_charm"></a>**Meridian Charm**<br>Foes within 3 that deal no damage on their turn gain Listless.<br>`utility_meridian_charm` | — | — | **Meridian Charm** — Foes within 3 that deal no damage on their turn gain Listless. | — | `charm` | 9 | Rift only | [The Noonday Demon](Bestiary-Demon#the-noonday-demon) | — |
| <a name="utility_scale_of_hearts" id="utility_scale_of_hearts"></a>**Scale of Hearts**<br>Your blows deal +4 against a foe with more current health than you.<br>`utility_scale_of_hearts` | — | — | **Scale of Hearts** — Your blows deal +4 against a foe with more current health than you. | — | `charm` | 11 | Rift only | [Jackal Weigher](Bestiary-Beast#jackal-weigher) | — |
| <a name="utility_sphinxs_riddle" id="utility_sphinxs_riddle"></a>**Sphinx's Riddle**<br>Each turn names a riddle for your side. Meet it by your next turn and gain Empowered.<br>`utility_sphinxs_riddle` | — | — | **The Riddle** — Asks a riddle each turn. Unanswered, takes no damage; met, can be hurt until its next turn; failed, heals 10%. | [Empowered](Statuses#status_empowered) | `charm` | 13 | Rift only | [Sphinx](Bestiary-Beast#sphinx) | — |
| <a name="utility_unpaid_tithe" id="utility_unpaid_tithe"></a>**The Unpaid Tithe**<br>Deal 50% more damage. You recover nothing between fights.<br>`utility_unpaid_tithe` | — | — | — | — | `charm` | 14 | Found | — | rewrites a rule: noRecovery, damageMultiplier |
| <a name="utility_written_charge" id="utility_written_charge"></a>**The Written Charge**<br>Every Marked foe is judged at once, and each blow grows with the number accused.<br>`utility_written_charge` | Skill 2 | Yourself · 14 mana · speed 6 | — | [Mark](Statuses#status_mark) | `signature` `holy` | 9 | Signature relic | — | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_anathema" id="ability_anathema"></a>**Anathema**<br>Inflicts Vulnerable: Holy.<br>`ability_anathema` | — | Enemy · reach 5 · 6 mana · speed 3 | [Vulnerable: Holy](Statuses#status_vulnerable_holy) | `utility` `holy` | 9 | 430g | — |
| <a name="ability_furys_verdict" id="ability_furys_verdict"></a>**Fury's Verdict**<br>Shoot a foe: Disarm it if it attacked last turn, Silence it if it cast, Root it if it moved.<br>`ability_furys_verdict` | Damage 16 → 28 | Enemy · reach 5 · 10 mana · speed 4 | — | `pierce` `physical` `ranged` | 15 | Rift only | — |
| <a name="ability_mark_of_heresy" id="ability_mark_of_heresy"></a>**Mark of Heresy**<br>Inflicts Mark.<br>`ability_mark_of_heresy` | — | Enemy · reach 5 · 5 mana · speed 3 | [Mark](Statuses#status_mark) | `utility` `holy` | 11 | 565g | — |
| <a name="ability_sentence" id="ability_sentence"></a>**Sentence**<br>Dispels a Marked foe's blessings, then strikes it; executes it under a third health.<br>`ability_sentence` | Damage 14 → 26 | Enemy · reach 2 · 14 mana · speed 5 | [Mark](Statuses#status_mark) | `holy` | 15 | 740g | — |
| <a name="ability_the_pyre" id="ability_the_pyre"></a>**The Pyre**<br>Every Marked enemy on the field takes holy fire at once.<br>`ability_the_pyre` | Damage 13 → 23 | Yourself · 18 mana · speed 6 | [Mark](Statuses#status_mark) | `holy` `fire` | 13 | 650g | — |
| <a name="ability_the_question" id="ability_the_question"></a>**The Question**<br>Takes a blessing from a Marked foe and puts it on yourself.<br>`ability_the_question` | — | Enemy · reach 1 · 6 stamina · speed 3 | [Mark](Statuses#status_mark) | `guile` | 9 | 255g | — |
| <a name="ability_thrones_verdict" id="ability_thrones_verdict"></a>**Throne's Verdict**<br>Light a 3x3 area. At the start of your next turn it deals holy damage.<br>`ability_thrones_verdict` | Damage 13 → 25 | Tile · reach 5 · square 1 · 14 mana · speed 4 · wind-up 5 | — | `holy` `magical` | 10 | Rift only | [The Throne](Bestiary-Humanoid#the-throne) |

