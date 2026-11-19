<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: ninja -->

# Ninja items

An **earned crossing**, opened by Mage 11 and Rogue 11.

> Avoids the blow and answers it. Blinks out of reach, leaves a clone standing to take the hit, and stays unseen until the strike that kills.

**18 items** — [Armor](#armor) 2 · [Utility](#utility) 7 · [Abilities](#abilities) 9

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Armor

| Item | Stats | Traits | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | --- |
| <a name="armor_smoke_mantle" id="armor_smoke_mantle"></a>**Smoke Mantle**<br>If you drew no blood last turn, you begin this one Invisible.<br>`armor_smoke_mantle` | Defense 3 → 13<br>Movement -1 | **Smoke Mantle** — Draw no blood on a turn and you open the next one Invisible. | `leather` `illusion` | 11 | Found | — |
| <a name="armor_whiteout_cloak" id="armor_whiteout_cloak"></a>**Whiteout Cloak**<br>Unseen to foes more than 2 tiles away.<br>`armor_whiteout_cloak` | Magic Defense 3 → 13<br>Movement -1 | **Whiteout** — Unseen to foes more than 2 tiles away. | `cloth` | 11 | Rift only | [The Dread of the Whiteout](Bestiary-Beast#the-dread-of-the-whiteout) |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_ambush_charm" id="utility_ambush_charm"></a>**Ambush Charm**<br>Adjacent weapons land a critical on a turn you open Invisible.<br>`utility_ambush_charm` | — | — | — | — | `illusion` | 11 | Rift only | [Sabertooth](Bestiary-Beast#sabertooth) | — |
| <a name="utility_decoy" id="utility_decoy"></a>**Decoy**<br>Plants a double and turns you Invisible until your next turn. A thief grabs this first.<br>`utility_decoy` | — | Tile · reach 1 · 8 stamina · speed 4 | — | [Invisible](Statuses#status_invisible) | `trick` `illusion` | 15 | Found | — | — |
| <a name="utility_mirror_shard" id="utility_mirror_shard"></a>**Mirror Shard**<br>Copies the traits of the item to its right.<br>`utility_mirror_shard` | Luck 1 | — | — | — | `charm` | 11 | Found | — | — |
| <a name="utility_substitution" id="utility_substitution"></a>**Substitution**<br>Redirects a blow that would hit you onto a clone, swapping you to its tile.<br>`utility_substitution` | Luck 2 | — | **Substitution** — A blow that would land on you kills a standing clone instead, and the two of you trade places. | — | `charm` `illusion` | 11 | Found | — | — |
| <a name="utility_fourth_shadow" id="utility_fourth_shadow"></a>**The Fourth Shadow**<br>Doubles your clones, then each one damages every foe beside it.<br>`utility_fourth_shadow` | Luck 2 | Yourself · 12 mana · speed 5 | — | — | `signature` `shadow` | 11 | Signature relic | — | — |
| <a name="utility_the_hourglass" id="utility_the_hourglass"></a>**The Hourglass**<br>When a foe ends its turn beside you, reappear up to 4 tiles away. The tile you left sleeps whoever stops on it.<br>`utility_the_hourglass` | — | — | **Run Through the Glass** — When a foe ends its turn beside you, run out as sand and reform elsewhere. The tile you left sleeps whoever stops on it. | — | `charm` `earth` | 11 | Rift only | **[The Sandman](Bestiary-Elemental#the-sandman)**<br>Sloth lieutenant, #2 in the queue | cannot be stolen |
| <a name="utility_quick_draw" id="utility_quick_draw"></a>**The Quick Draw**<br>Raises speed by 3. Every ability costs 2 more stamina.<br>`utility_quick_draw` | Speed 3 | — | — | — | `trinket` | 12 | Found | — | rewrites a rule: staminaSurcharge |

## Abilities

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_borrowed_face" id="ability_borrowed_face"></a>**Borrowed Face**<br>Once a fight, become the last foe you killed for 3 turns: its stats and kit replace yours. Your health stays yours.<br>`ability_borrowed_face` | — | Yourself · 6 stamina · speed 3 | **Faces of the Slain** — Each foe you kill leaves you its face for the rest of the fight. | [Stolen Face](Statuses#status_stolen_face) | `guile` `illusion` `utility` | 12 | Rift only | [Faceless](Bestiary-Humanoid#faceless) |
| <a name="ability_doppel_step" id="ability_doppel_step"></a>**Doppel-Step**<br>Become an exact copy (stats and kit) of any body, ally or foe, until the end of your next turn. Your health stays yours.<br>`ability_doppel_step` | — | unit · reach 4 · 8 stamina · speed 3 | — | [Doppel-Step](Statuses#status_doppel_step) | `guile` `illusion` `utility` | 12 | Rift only | [Doppelganger](Bestiary-Humanoid#doppelganger) |
| <a name="ability_mirage_step" id="ability_mirage_step"></a>**Mirage Step**<br>Leave an illusion on your tile and blink 3 tiles. A foe that targets the illusion wastes its action.<br>`ability_mirage_step` | — | Tile · reach 3 · 8 stamina · speed 3 | — | — | `illusion` `movement` | 11 | Rift only | [Mirage](Bestiary-Elemental#mirage) |
| <a name="ability_mirror_image" id="ability_mirror_image"></a>**Mirror Image**<br>Plants a fragile double of you and turns you Invisible until your next turn.<br>`ability_mirror_image` | — | Tile · reach 1 · 8 mana · speed 4 | — | [Invisible](Statuses#status_invisible) | `illusion` `utility` | 14 | 695g | — |
| <a name="ability_scatterlight" id="ability_scatterlight"></a>**Scatterlight**<br>Throws three doubles onto random nearby tiles, and swaps you into one of their places.<br>`ability_scatterlight` | — | Yourself · 14 mana · speed 5 | — | — | `illusion` `utility` | 12 | 610g | — |
| <a name="ability_shadow_trade" id="ability_shadow_trade"></a>**Shadow Trade**<br>Trades places with one of your clones, at any distance.<br>`ability_shadow_trade` | — | Yourself · 6 mana · speed 2 | — | — | `illusion` `utility` | 11 | 300g | — |
| <a name="ability_splitting_image" id="ability_splitting_image"></a>**Splitting Image**<br>Split into two of you for 2 turns, sharing one health pool. Both act.<br>`ability_splitting_image` | — | Tile · reach 1 · 12 mana · speed 4 | — | [Split](Statuses#status_split) | `illusion` `utility` | 12 | Rift only | **[The Many Faced One](Bestiary-Humanoid#the-many-faced-one)**<br>Envy general, #2 in the queue |
| <a name="ability_steel_thread" id="ability_steel_thread"></a>**Steel Thread**<br>Roots a foe within 4 and inflicts Mark.<br>`ability_steel_thread` | — | Enemy · reach 4 · 6 stamina · speed 3 | — | [Mark](Statuses#status_mark)<br>[Root](Statuses#status_root) | `guile` `physical` | 11 | Rift only | [Oni Shadow](Bestiary-Humanoid#oni-shadow) |
| <a name="ability_vanishing_strike" id="ability_vanishing_strike"></a>**Vanishing Strike**<br>Strikes a foe, slips back a tile, and turns you Invisible until your next turn.<br>`ability_vanishing_strike` | Damage 11 → 21 | Enemy · reach 1 · 7 stamina · speed 2 | — | [Invisible](Statuses#status_invisible) | `pierce` `physical` `guile` | 11 | 475g | — |

