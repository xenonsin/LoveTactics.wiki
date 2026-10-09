<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: battlemage -->

# Battlemage items

An **earned crossing**, opened by Fighter 12 and Mage 12.

> Casts with the swing. Folds a spell into a melee attack, so a single action both strikes and casts.

**12 items** — [Utility](#utility) 10 · [Abilities](#abilities) 2

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="utility_arcane_conduit" id="utility_arcane_conduit"></a>**Arcane Conduit**<br>Grid neighbours deal and heal 50% more, consuming 2 Arcane each time. Casting banks Arcane.<br>`utility_arcane_conduit` | Magic Damage 2 | — | **Arcane Conduit** — Increases what items beside this one in the grid deal or heal by 50%. Consumes 2 Arcane each time. | — | `charm` `magical` | 12 | Found | [The Undertow](Bestiary-Humanoid#the-undertow) |
| <a name="utility_battle_casting" id="utility_battle_casting"></a>**Battle Casting**<br>Reduces the mana cost of your spells while a foe is adjacent. On damage dealt with a weapon: restore mana.<br>`utility_battle_casting` | Spell Discount 30 → 40<br>Strike Refund 3 → 8<br>Defense 1 | — | **Battle Casting** — Reduces the mana cost of your spells while a foe is adjacent. On damage dealt with a weapon: restore mana. | — | `charm` `magical` | 12 | Found | • [Oni Battlemage](Adventurers#battlemage) *(carried)*<br>• [The Sire](Bestiary-Undead#the-sire) *(carried)*<br>• [The Undertow](Bestiary-Humanoid#the-undertow) |
| <a name="utility_coal_in_the_fist" id="utility_coal_in_the_fist"></a>**Coal in the Fist**<br>Your weapon blows set the struck tile alight.<br>`utility_coal_in_the_fist` | — | — | **Coal in the Fist** — Your weapon blows set the struck tile alight. | — | `fire` | 12 | Rift only | [Blaze](Bestiary-Elemental#blaze) |
| <a name="utility_hearth_hunger" id="utility_hearth_hunger"></a>**Hearth Hunger**<br>Increase weapon damage by 3 against a Burning foe.<br>`utility_hearth_hunger` | — | — | **Hearth Hunger** — Increase weapon damage against a Burning foe. | [Burn](Statuses#status_burn) | `fire` | 12 | Rift only | [Chimera](Bestiary-Beast#chimera) |
| <a name="utility_mana_edge" id="utility_mana_edge"></a>**Mana Edge**<br>Your blows strike whichever of the foe's defense or magic defense is lower, and deal +3 damage.<br>`utility_mana_edge` | — | — | **Mana Edge** — Your blows strike whichever of the foe's defense or magic defense is lower, and deal +3 damage. | — | `charm` | 15 | Rift only | — |
| <a name="utility_resonant_grip" id="utility_resonant_grip"></a>**Resonant Grip**<br>Weapon strikes carry the element of your last cast.<br>`utility_resonant_grip` | Magic Damage 2 | — | **Resonant Grip** — Your weapon strikes carry the element of whatever you last cast. | — | `charm` | 12 | Found | — |
| <a name="utility_spellstrike" id="utility_spellstrike"></a>**Spellstrike**<br>Adjacent weapons gain magical and inflict Burn.<br>`utility_spellstrike` | Magic Damage 2 | — | — | [Burn](Statuses#status_burn) | `charm` `fire` | 12 | Found | • [Oni Battlemage](Adventurers#battlemage) *(carried)*<br>• [The Undertow](Bestiary-Humanoid#the-undertow) |
| <a name="utility_static_coil" id="utility_static_coil"></a>**Static Coil**<br>Each tile you walk stores a charge (to 5); your next lightning cast deals +3 per charge.<br>`utility_static_coil` | — | — | **Static** — Each tile you walk stores a charge (to 5); your next lightning cast deals +3 per charge. | [Static](Statuses#status_static) | `lightning` | 12 | Rift only | [Arc](Bestiary-Elemental#arc) |
| <a name="utility_bared_head" id="utility_bared_head"></a>**The Bared Head**<br>Raises maximum mana and stamina by 4 each. Lowers maximum health by 8.<br>`utility_bared_head` | Max Health -8<br>Max Mana 4<br>Max Stamina 4 | — | — | — | `charm` | 12 | Found | — |
| <a name="utility_folded_word" id="utility_folded_word"></a>**The Folded Word**<br>Grants your next three blows the element of your last spell.<br>`utility_folded_word` | Magic Damage 2 | Yourself · 10 mana · speed 4 | — | [Arcane Cultivation](Statuses#status_arcane_cultivation)<br>[Empowered](Statuses#status_empowered) | `signature` `arcane` | 12 | Signature relic | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| <a name="ability_arcane_cleave" id="ability_arcane_cleave"></a>**Arcane Cleave**<br>Inflicts Burn.<br>`ability_arcane_cleave` | Damage 13 → 23 | Enemy · reach 1 · 8 stamina · speed 4 | [Burn](Statuses#status_burn) | `magical` `fire` | 12 | 565g |
| <a name="ability_ball_lightning" id="ability_ball_lightning"></a>**Ball Lightning**<br>Dash in a straight line up to 5 tiles to an empty one, through bodies, striking each with lightning.<br>`ability_ball_lightning` | Damage 11 → 21 | Tile · reach 5 · area · 10 mana · speed 4 | — | `lightning` `magical` | 12 | Rift only |

